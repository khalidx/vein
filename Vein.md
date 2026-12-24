#!/bin/sh
# Vein • a network of small named services

    set -eu
    cd "$(dirname "$0")"
    extract() { awk -v tag="$1" '$0=="```"tag {on=1;next} /^```$/ {on=0} on' Vein.md > "$2"; }
    extract blood main.blood
    extract javascript host.mjs
    extract html index.html
    extract server serve.mjs
    extract meetingtest meeting.test.mjs
    node --test meeting.test.mjs
    if [ -x ../.tools/blood ]; then . ../.tools/env; fi
    blood check
    blood test --engine vm
    blood lint
    if [ "${1:-}" = --native ]; then
        shift
        if [ -x ../.tools/so-cc ]; then export BLOOD_CC="$PWD/../.tools/so-cc"; fi
        blood build vein.handle --dev --emit cdylib -o vein.so
        VEIN_NATIVE=1 exec node host.mjs "$@"
    fi
    blood build vein.handle --dev --target wasm32 --emit cdylib -o vein.wasm
    if [ "${1:-}" = --serve ]; then exec node serve.mjs; fi
    exec node host.mjs "$@"
    exit 1

## 1. What if a file were just a question?

Run `./Vein.md` to extract the fenced blocks, check and test the Blood library,
compile it to WebAssembly and exchange real UDP messages over loopback. Edit
this book, not the generated files. Requires Blood 0.0.21, LLVM with wasm-ld
and Node 22+. After building, `node host.mjs` runs without a compiler.
Use `./Vein.md --serve` to build and start the browser invitation lab instead.
On 64-bit Linux with Node 26.15, `./Vein.md --native` uses experimental
Node FFI instead. Repeat without rebuilding via `VEIN_NATIVE=1 node host.mjs`.

Suppose a phone wants two facts about a laptop. Rather than mount a filesystem,
walk a tree, open handles and eventually close them, ask `desk` for `/name`
and `/motd` together. The peer already knows its own name. No per-client state,
no setup packet, and no central resolver on the hot path. This trades away
open-file semantics. It is a candidate for lower cold-read latency, not a claim
about 9P throughput, cached reads or pipelined clients.

The **carrier** delivers one complete record. UDP already does that, as do
WebRTC data channels. A TCP adapter would need a length prefix. Do not make
all traffic wait for retransmission just because one service needs ordering.

## 2. Eight bytes before the address

`52 01 | kind:u8 | name-size:u8 | tag:u32be | destination | body`

The tag belongs to the caller, not the route. A reply copies it and echoes the
requested name. The name is a local label (1–32 lowercase ASCII letters, digits
or internal hyphens), not proof of identity. Records are capped at 1200 bytes
including the header; a carrier may impose a smaller limit. There is no
fragmentation. We check sizes before slicing and never cast network bytes to
native structs. The host supplies two disjoint buffers.

```blood
namespace vein

priv fn label(s: [u8]) -> bool {
    if s.len() == 0 || s.len() > 32 { return false }
    for i in 0..s.len() {
        let c = s[i]
        if c >= 97 && c <= 122 { continue }
        if c >= 48 && c <= 57 { continue }
        if c != 45 || i == 0 || i + 1 == s.len() { return false }
    }
    true
}

priv fn same(a: [u8], b: [u8]) -> bool {
    if a.len() != b.len() { return false }
    for i in 0..a.len() {
        if a[i] != b[i] { return false }
    }
    true
}

@export("vein_pack")
pub fn pack(kind: u8, tag: u32, name: [u8], body: [u8], mut dst: [u8]) -> u32 {
    if !label(name) || body.len() > 1200 { return 0 }
    let n = 8 + name.len() + body.len()
    if n > 1200 || n > dst.len() { return 0 }
    dst[0] = 82
    dst[1] = 1
    dst[2] = kind
    dst[3] = name.len().to_u8()
    for i in 0..4u64 {
        dst[4 + i] = ((tag.to_u64() >> (24 - 8 * i)) & 255).to_u8()
    }
    for i in 0..name.len() { dst[8 + i] = name[i] }
    for i in 0..body.len() { dst[8 + name.len() + i] = body[i] }
    n.to_u32()
}
```

## 3. A tiny virtual namespace

READ (1) takes one to sixteen LF-separated paths. The answer contains one
line per path, in order. `+` introduces a value, `-` means absent. Values
in this profile are single-line. The namespace deliberately has no host file
access. Invalid batches fail as a unit; no partial success escapes.

```blood
priv fn welcome_text() -> str { "hello from Vein" }

priv fn read_many(name: [u8], body: [u8]) -> str {
    let paths = std.text.from_utf8_slice(body) ?? ""
    let parts = paths.split("\n")
    if parts.len() > 16 || paths.is_empty() || paths.ends_with("\n") { return "" }
    let result = ""
    for path in parts {
        if !path.starts_with("/") { return "" }
        if !result.is_empty() { result.push("\n") }
        if path == "/name" {
            result.push("+")
            result.push(std.text.from_utf8_slice(name) ?? "")
        } else if path == "/motd" {
            result.push("+")
            result.push(welcome_text())
        } else if path == "/" {
            result.push("+name motd echo")
        } else {
            result.push("-")
        }
    }
    result
}
```

## 4. The receiving end

SEND (2) delivers a datagram without replying. PIPE (3) carries arbitrary
bytes to a single built-in echo endpoint; think of it as a test plug for a
service tunnel, not a general proxy. No host or port comes from the wire.
The host selects an ordered channel for PIPE if available. UDP PIPE is only
an echo datagram. Replies use 129 and 131. The receiver returns a byte count,
zero to drop, or -1 for a delivered SEND. Replies never generate replies.

### 4.1 A capability that lasts one sentence

[Cap’n Proto RPC](https://capnproto.org/rpc) lets callers invoke a method on
an earlier call's promised result. Vein borrows this and connection-local
object authority, not the Cap’n Proto encoding. Our smaller trade: a **sentence**
is one request containing up to 16 two-byte (receiver, method) instructions.
Slot zero is the root the receiver granted this channel, never a wire-supplied
permission. Later slots refer only to earlier results in this packet. This
removes the need for reference counting, a remote heap or a release packet.

CALL = 4, RETURN = 132. Example in hex: 00 01  01 03  01 04. Open the welcome
object (1), then ask that same result for its UTF-8 byte length (3) and text
(4). Opening the name (2) requires a full root. Results are LF-separated:
@ means a packet-local object, + a scalar, ! a failed call. A failed dependency
cannot turn into root. Only read-only methods exist, so retry is safe. This
is not arbitrary code execution, persistent delegation or wire compatibility.

```blood
priv fn sentence(local: [u8], body: [u8], grant: u8) -> str {
    if body.len() == 0 || body.len() > 32 || body.len() % 2 != 0 { return "!format" }
    let slots: Vec<u8> = [0]
    let result = ""
    for i in 0..(body.len() / 2) {
        let target = body[i * 2].to_u64()
        let method = body[i * 2 + 1]
        let object: u8 = 0
        if i > 0 { result.push("\n") }
        if target == 0 {
            if method == 1 || (method == 2 && grant == 2) {
                object = method
                result.push("@")
            } else { result.push("!denied") }
        } else if target >= slots.len() || slots[target] == 0 {
            result.push("!dependency")
        } else {
            let value = if slots[target] == 1 { welcome_text() } else { std.text.from_utf8_slice(local) ?? "" }
            if method == 3 { result.push("+${value.len()}") }
            else if method == 4 { result.push("+$value") }
            else { result.push("!method") }
        }
        slots.push(object)
    }
    result
}

test "a sentence can fan out but not widen its grant" {
    assert sentence(b"desk", b"\x00\x01\x01\x03\x01\x04", 1) == "@\n+15\n+hello from Vein"
    assert sentence(b"desk", b"\x00\x02\x01\x04", 1) == "!denied\n!dependency"
    assert sentence(b"desk", b"\x00\x02\x01\x04", 2) == "@\n+desk"
    assert sentence(b"desk", b"\x01\x04", 1) == "!dependency"
    assert sentence(b"desk", b"x", 1) == "!format"
    assert sentence(b"desk", b"\x00\x01\x01\x03\x02\x04", 1) == "@\n+15\n!dependency"
    assert sentence(b"desk", b"\x00\x01\x01\x09", 1) == "@\n!method"
    assert sentence(b"desk", b"1234567890123456789012345678901234", 1) == "!format"
}

@export("vein_handle")
pub fn handle(grant: u8, local: [u8], packet: [u8], mut dst: [u8]) -> i32 {
    if packet.len() < 9 || packet.len() > 1200 { return 0 }
    if packet[0] != 82 || packet[1] != 1 || !label(local) { return 0 }
    let start = 8 + packet[3].to_u64()
    if start > packet.len() || !same(local, packet[8..start]) { return 0 }
    let kind = packet[2]
    if grant != 1 && grant != 2 { return 0 }
    if grant == 1 && kind != 4 { return 0 }
    if kind == 2 { return -1 }
    let tag: u32 = 0
    for i in 4u64..8u64 { tag = tag * 256 + packet[i].to_u32() }
    let body = packet[start..packet.len()]
    if kind == 4 { return pack(132, tag, local, sentence(local, body, grant), mut dst).to_i32() }
    if kind == 3 { return pack(131, tag, local, body, mut dst).to_i32() }
    if kind != 1 { return 0 }
    let answer = read_many(local, body)
    if answer.is_empty() { return 0 }
    pack(129, tag, local, answer, mut dst).to_i32()
}

test "batch keeps order and reports missing paths" {
    assert read_many(b"desk", b"/name\n/no\n/motd") == "+desk\n-\n+hello from Vein"
    assert read_many(b"desk", b"/name\nbad") == ""
}

test "wire vector and reply suppression" {
    let dst = std.bytes.of_str("................................")
    let n = handle(2, b"desk", b"R\x01\x01\x04\x00\x00\x00\x01desk/name", mut dst)
    assert n == 17
    assert same(dst[0..17], b"R\x01\x81\x04\x00\x00\x00\x01desk+desk")
    let scratch = std.bytes.of_str("................................")
    assert handle(2, b"desk", dst[0..17], mut scratch) == 0
    assert handle(2, b"desk", b"R\x01\x02\x04\x00\x00\x00\x01desk!", mut scratch) == -1
}

test "names are bounded and canonical" {
    assert label(b"desk-2")
    assert !label(b"Desk") && !label(b"-a") && !label(b"a-")
    assert !label(b"123456789012345678901234567890123")
}
```

## 5. Give the same machine two sets of sockets

WebAssembly cannot open a UDP socket in a browser. The adapter owns I/O,
not the packet grammar or service implementation. Reserve one scratch area
per instance, copy out every result before the next synchronous call, and
never retain a view across a call that might grow memory.

```javascript
const enc = new TextEncoder(), dec = new TextDecoder()
const bytes = x => typeof x === 'string' ? enc.encode(x) : x
const text = x => dec.decode(x)
const node = typeof window === 'undefined'
const native = node && process.env.VEIN_NATIVE==='1'
async function openNative() {
  const {dlopen}=await import('node:ffi')
  const {fileURLToPath}=await import('node:url')
  const slices=['buffer','uint64','buffer','uint64','buffer','uint64']
  return dlopen(fileURLToPath(new URL('./vein.so',import.meta.url)),{
    vein_pack:{arguments:['uint8','uint32',...slices],return:'uint32'},
    vein_handle:{arguments:['uint8',...slices],return:'int32'}
  }).functions
}
async function openWasm() {
const source = node ? await (await import('node:fs/promises')).readFile(new URL('./vein.wasm', import.meta.url))
                    : await (await fetch('./vein.wasm')).arrayBuffer()
const {instance:{exports:e}} = await WebAssembly.instantiate(source, {})
e.__wasm_call_ctors?.()
return e
}
const e = native ? await openNative() : await openWasm()
const scratch = native ? Buffer.alloc(1200) : null
const base = native ? 1 : e.blood_alloc(2432,16)
if (!base) throw Error('no scratch space')
const data = base+32, out = data+1200
function load(name, payload) {
  const a = bytes(name), b = bytes(payload)
  if (a.length>32 || b.length>1200) throw RangeError('record too large')
  if(native) return [Buffer.from(a),BigInt(a.length),Buffer.from(b),BigInt(b.length),scratch,1200n]
  const m = new Uint8Array(e.memory.buffer)
  m.set(a,base); m.set(b,data)
  return [base,a.length,data,b.length,out,1200]
}
const copy = n => native ? new Uint8Array(scratch.subarray(0,n)) : new Uint8Array(e.memory.buffer,out,n).slice()
```

### 5.1 Plan locally, await once

`open` returns a reference to a future object, not its contents. Each method
captures the index of that object. This is enough to express a fork without
a general expression language. Only the transport waits for the network.
The planner is a convenience, **not** an access check: even a hand-crafted
packet goes through Blood's grant and dependency checks.

```javascript
export function plan(build) {
  const wire=[]
  function emit(target,method) {
    if(wire.length>=32) throw RangeError('At most 16 calls per sentence')
    wire.push(target,method)
    return wire.length/2
  }
  build({open(resource){
    if(resource!=='welcome' && resource!=='name') throw RangeError('Unknown object')
    const ref=emit(0,resource==='welcome'?1:2)
    return {size:()=>emit(ref,3),read:()=>emit(ref,4)}
  }})
  if(!wire.length) throw RangeError('Empty sentence')
  return Uint8Array.from(wire)
}
export const welcome = () => plan(root=>{
  const message=root.open('welcome')
  message.size()
  message.read()
})

// A transport resolves with a correlated RETURN body, never with a new grant.
export async function call(request,body) {
  const reply=await request(4,body)
  if(!reply) throw Error('No matching return')
  const lines=text(reply).split('\n')
  if(lines.length!==body.length/2) throw Error('Wrong number of results')
  return lines.map((line,i)=>{
    if(line.startsWith('!')) return {error:line.slice(1)}
    if(body[2*i]===0 && line==='@') return {slot:i+1}
    if(body[2*i]!==0 && line.startsWith('+')) {
      if(body[2*i+1]===4) return {value:line.slice(1)}
      if(body[2*i+1]===3 && /^\+\d{1,4}$/.test(line)) return {value:Number(line.slice(1))}
    }
    throw Error('Invalid RPC result')
  })
}
export function pack(kind,tag,name,body) {
  const n = e.vein_pack(kind,tag,...load(name,body))
  if (!n) throw RangeError('invalid label or record size')
  return copy(n)
}
export function receive(name,record,deliver=()=>{},grant=2) {
  if (record.length>1200) return null
  const n = e.vein_handle(grant,...load(name,record))
  if (n===-1) deliver(record.slice(8+record[3]))
  return n>0 ? copy(n) : null
}
// A response must match a pending request on this same carrier.
export function answer(request,reply) {
  const start = 8+request[3]
  if (reply.length<start || reply.length>1200 || ![1,3,4].includes(request[2])) return null
  for(let i=0;i<start;i++) if(reply[i] !== request[i]+(i===2?128:0)) return null
  return reply.slice(start)
}
```

## 6. A direct link with no configuration

The default demo binds two ephemeral UDP ports on 127.0.0.1. A connected
client socket restricts the return path to the chosen endpoint. Real traffic
outside loopback needs an authenticated carrier. Don't expose this raw demo
as a public UDP reflector. Here, compare the wire to an independent known
vector before trusting a round trip, then exercise loss by dropping bad input.

```javascript
if (node && process.argv[1] && import.meta.url===(await import('node:url')).pathToFileURL(process.argv[1]).href) {
  const {default:assert} = await import('node:assert/strict')
  const {createSocket} = await import('node:dgram')
  const {once} = await import('node:events')
  const request = pack(1,0x89abcdef,'desk','/name')
  assert.equal(Buffer.from(request).toString('hex'),'5201010489abcdef6465736b2f6e616d65')
  const reply = receive('desk',request)
  assert.equal(text(answer(request,reply)),'+desk')
  assert.equal(answer(pack(1,1,'desk','/name'),reply),null)
  assert.equal(receive('desk',reply),null)
  assert.equal(receive('phone',request),null)
  for(let n=0;n<=12;n++) assert.equal(receive('desk',request.slice(0,n)),null)
  for(const [i,v] of [[0,0],[1,2],[2,99],[3,255],[12,255]]) {
    const bad=request.slice(); bad[i]=v; assert.equal(receive('desk',bad),null)
  }
  assert.throws(()=>pack(3,0,'desk',new Uint8Array(1189)))
  assert.equal(receive('desk',pack(1,1,'desk',Array(17).fill('/').join('\n'))),null)
  for(const kind of [1,2,3]) {
    assert.equal(receive('desk',pack(kind,1,'desk','/name'),()=>assert.fail(),1),null)
  }
  const restricted=pack(4,3,'desk',Uint8Array.of(0,2,1,4))
  assert.equal(text(answer(restricted,receive('desk',restricted,undefined,1))),'!denied\n!dependency')
  assert.equal(receive('desk',restricted,undefined,0),null)
  const server=createSocket('udp4'), client=createSocket('udp4')
  const local='127.0.0.1'
  try {
    server.bind(0,local); await once(server,'listening')
    client.connect(server.address().port,local); await once(client,'connect')
    let delivered=0
    server.on('message',(p,r)=>{
      const response=receive('desk',p,b=>{ delivered++; assert.equal(text(b),'awake'); console.log('SEND →',text(b)) })
      if(response) server.send(response,r.port,r.address)
    })
    const wait=(s)=>once(s,'message',{signal:AbortSignal.timeout(2500)})
    const seen=wait(server); client.send(pack(2,0,'desk','awake')); await seen
    assert.equal(delivered,1)
    async function exchange(p) {
      const pending=wait(client); client.send(p)
      const [r]=await pending
      return answer(p,new Uint8Array(r))
    }
    assert.deepEqual(welcome(),Uint8Array.of(0,1,1,3,1,4))
    assert.throws(()=>plan(()=>{}))
    assert.throws(()=>plan(root=>{for(let i=0;i<17;i++) root.open('name')}))
    await assert.rejects(call(async()=>bytes('@'),welcome()),/number of results/)
    let trips=0
    const requestRpc=(kind,body)=>exchange(pack(kind,3+trips++,'desk',body))
    const results=await call(requestRpc,welcome())
    assert.equal(trips,1)
    assert.deepEqual(results,[{slot:1},{value:15},{value:'hello from Vein'}])
    console.log('CALL open → size + read (one round trip)',results)
    const fork=plan(root=>{
      const name=root.open('name'), message=root.open('welcome')
      message.read(); name.read(); message.size()
    })
    assert.deepEqual(await call(requestRpc,fork),[
      {slot:1},{slot:2},{value:'hello from Vein'},{value:'desk'},{value:15}
    ])
    const limited=async(kind,body)=>{
      const p=pack(kind,5,'desk',body)
      return answer(p,receive('desk',p,undefined,1))
    }
    assert.deepEqual(await call(limited,fork),[
      {error:'denied'},{slot:2},{value:'hello from Vein'},{error:'dependency'},{value:15}
    ])
    const paths=process.argv.slice(2)
    const query=paths.length ? paths.join('\n') : '/name\n/motd\n/missing'
    const result=text(await exchange(pack(1,1,'desk',query)))
    if(!paths.length) assert.equal(result,'+desk\n+hello from Vein\n-')
    console.log('READ desk (one request, one response)\n'+result)
    const binary=Uint8Array.from({length:1188},(_,i)=>i)
    assert.deepEqual(await exchange(pack(3,2,'desk',binary)),binary)
    console.log('PIPE → 1188 bytes intact · UDP loopback passed')
    if (process.env.VEIN_BENCH === "1") {
      const times=[]
      for(let i=0;i<1100;i++) {
        const start=performance.now()
        const value=await exchange(pack(1,i+10,"desk","/name\n/motd"))
        assert.equal(text(value),"+desk\n+hello from Vein")
        if(i>=100) times.push((performance.now()-start)*1000)
      }
      times.sort((a,b)=>a-b)
      console.log(`1000 two-path loopback reads, µs: p50 ${times[499].toFixed(1)}, p95 ${times[949].toFixed(1)}`)
    }
  } finally { client.close(); server.close() }
}
```

## 7. Two browsers, no account

Run `node serve.mjs` and open `http://127.0.0.1:8787`. Click **Invite**,
copy the private link, open it in another tab and press **Join**. Click
**Open welcome → size + read** on either side. The server carries signaling
only. Once connected, calls go directly over the WebRTC data channel.

For the original unrestricted demo expand **Full access** and click
**Pair a new tab**. Only this shortcut uses same-origin window messages
instead of the meeting service. For manual signaling, choose
**Create** in one, paste its offer in the other and press **Accept**. Paste
the answer back in the first and press **Finish**. Then either peer can ask
the other for its namespace, send a note or use the ordered echo channel.
For manual pairing on phones, host just `index.html`, `host.mjs` and `vein.wasm` on HTTPS.
Exchange descriptions only through a trusted private channel: they contain
connection details and authenticate the WebRTC negotiation. No STUN/TURN
service is configured; expect same-machine or reachable LAN peers, not
arbitrary NAT traversal. Refresh to forget a pairing.

```html
<!doctype html><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Vein · peer lab</title>
<style>
body{background:#10272b;color:#e8f3eb;font:17px/1.5 system-ui;max-width:42rem;margin:6vh auto;padding:0 1rem}h1{font-size:3em;margin:0}button,input,textarea{font:inherit;border:1px solid #527776;border-radius:.45rem;padding:.5rem;margin:.25rem 0;max-width:100%;box-sizing:border-box}button{background:#a7f4cb;color:#10272b;cursor:pointer}button:disabled{opacity:.45}input,textarea,pre{background:#19373c;color:inherit}textarea,pre{width:100%;font:14px/1.5 monospace}pre{white-space:pre-wrap;overflow-wrap:anywhere}fieldset{border:none;padding:0}small{color:#ace2e1}
</style>
<h1>Vein</h1><small>DIRECT LINK / WEBRTC</small>
<p id="scope">Share one read-only welcome object with another browser.</p>
<button hidden id="join">Join</button> <button hidden id="leave">Leave</button>
<div hidden id="share"><label>Private link · one use · expires in 2 minutes<br><input id="link" readonly></label> <button id="copy">Copy link</button></div>
<div id="pairing"><button id="invite">Invite</button>
<details><summary>Full access · lab pairing</summary>
<p><button id="local">Pair a new tab</button></p>
<p>Or, on separate devices: create an offer or paste one and accept it. Send the resulting text back privately. The creator pastes the answer and finishes.</p>
<textarea id="code" rows="3" aria-label="Private pairing description"></textarea>
<button id="create">Create</button> <button id="accept">Accept</button> <button id="finish">Finish</button></details></div>
<p id="state">Not paired</p>
<fieldset disabled id="actions"><legend>2. Ask the other peer</legend>
<button id="rpc">Open welcome → size + read</button>
<div id="legacy"><button id="read">Read /name + /motd</button><br>
<input id="msg" value="hello" maxlength="250" aria-label="Message">
<button id="send">Send note</button> <button id="pipe">Ordered echo</button></div></fieldset>
<pre id="log" aria-live="polite"></pre>
<script type="module">
window.addEventListener("hashchange",()=>{if(location.hash.startsWith("#join="))location.reload()})
const invitation=location.hash.startsWith('#join=') ? location.hash.slice(6) : ''
if(invitation) history.replaceState(null,'',location.pathname)
const {pack,receive,answer,welcome,call}=await import('./host.mjs')
const el=id=>document.getElementById(id), code=el('code')
const pc=new RTCPeerConnection({iceServers:[]}), channels={}, pending=new Map()
const log=s=>el('log').textContent=(s+'\n'+el('log').textContent).slice(0,4000)
const text=b=>new TextDecoder().decode(b)
let me,peer,tag=0,grant=2
function status(){
  const ready=grant!==0 && ['ordered','notes'].every(k=>channels[k]?.readyState==='open')
  el('actions').disabled=!ready
  el('state').textContent=ready?`${me} ↔ ${peer}`:pc.connectionState
  if(ready) code.value=''
  if(['closed','failed'].includes(pc.connectionState) || channels.ordered?.readyState==='closed'){
    grant=0
    el('actions').disabled=true
    for(const q of pending.values()) q.reject(Error('Link closed'))
    pending.clear()
  }
}
pc.onconnectionstatechange=status
function attach(c){
  if(!['ordered','notes'].includes(c.label)||channels[c.label]) return c.close()
  channels[c.label]=c; c.binaryType='arraybuffer'; c.onopen=c.onclose=status
  c.onmessage=({data})=>{
    if(!(data instanceof ArrayBuffer)||data.byteLength>1200) return
    const p=new Uint8Array(data)
    if((p[2]===2)!==(c.label==='notes')) return
    if(p.length>=8 && p[2]>=128){
      const id=new DataView(data).getUint32(4), q=pending.get(id)
      if(!q) return
      const result=answer(q.packet,p)
      if(result){pending.delete(id);q.resolve(result)}
      return
    }
    const r=receive(me,p,b=>log(`note → ${text(b)}`),grant)
    if(r && c.bufferedAmount<65536) c.send(r)
  }
}
pc.ondatachannel=ev=>attach(ev.channel)
async function describe(){
  await pc.setLocalDescription()
  // Some browsers keep looking for more interfaces after finding a usable route.
  el('state').textContent='Gathering local routes…'
  if(pc.iceGatheringState!=='complete') await new Promise(resolve=>{
    const done=()=>{clearTimeout(timer);pc.removeEventListener('icegatheringstatechange',check);resolve()}
    const check=()=>{if(pc.iceGatheringState==='complete')done()}
    const timer=setTimeout(done,4000)
    pc.addEventListener('icegatheringstatechange',check)
  })
  if(!pc.localDescription.sdp.includes('a=candidate:')) throw Error('No local WebRTC route. Check browser permissions and refresh.')
  el('state').textContent='Waiting for peer…'
  if(grant===2){code.value=JSON.stringify(pc.localDescription); code.select()}
}
function button(id,fn){el(id).onclick=async()=>{try{await fn()}catch(e){log(e.message)}}}
async function offer(){
  me='desk';peer='phone';attach(pc.createDataChannel('ordered'))
  attach(pc.createDataChannel('notes',{ordered:false,maxRetransmits:0}));await describe()
}
async function accept(description){
  me='phone';peer='desk';await pc.setRemoteDescription(description);await describe()
}
button('create',offer)
button('accept',()=>accept(JSON.parse(code.value)))
let child
button('local',()=>{
  if(me || child) throw Error('Refresh before starting another link')
  child=window.open('./#peer','_blank')
  if(!child) throw Error('Allow a new tab for this demo')
})
window.onmessage=async({origin,source,data})=>{
  if(origin!==location.origin || !source) return
  try {
    if(child===source && data==='ready' && !me){
      await offer(); child.postMessage(pc.localDescription.toJSON(),origin)
    } else if(source===window.opener && location.hash==='#peer' && !me && data?.type==='offer'){
      await accept(data); source.postMessage(pc.localDescription.toJSON(),origin)
    } else if(child===source && data?.type==='answer' && pc.signalingState==='have-local-offer'){
      await pc.setRemoteDescription(data)
    }
  } catch(e){log(e.message)}
}
if(location.hash==='#peer') window.opener?.postMessage('ready',location.origin)
button('finish',()=>pc.setRemoteDescription(JSON.parse(code.value)))
function send(kind,body){
  const c=channels[kind===2?'notes':'ordered']
  if(c.bufferedAmount>=65536 || pending.size>=32) throw Error('Busy; try again shortly')
  const id=++tag, packet=pack(kind,id,peer,body)
  c.send(packet)
  if(kind===2) return
  return new Promise((resolve,reject)=>{
    const timer=setTimeout(()=>{if(pending.delete(id))reject(Error('Timed out'))},5000)
    pending.set(id,{packet,
      resolve:value=>{clearTimeout(timer);resolve(value)},
      reject:error=>{clearTimeout(timer);reject(error)}
    })
  })
}
async function meet(op,key,description){
  const r=await fetch('/meet',{method:'POST',headers:{'Content-Type':'application/json'},
    body:JSON.stringify({op,key,description}),signal:AbortSignal.timeout(8000)})
  if(!r.ok) throw Error('Invitation unavailable, already claimed or expired. Start again.')
  return r.json()
}
let ticket,closed=false
function restrict(){
  grant=1
  el('pairing').hidden=true
  el('legacy').hidden=true
  el('leave').hidden=false
  el('scope').textContent='Welcome only · no notes, echo or name access'
}
button('leave',async()=>{
  closed=true;grant=0;pc.close();status()
  if(ticket) await meet('cancel',ticket).catch(()=>{})
  location.replace(location.pathname)
})
button('invite',async()=>{
  if(me||child) throw Error('Refresh before starting another link')
  restrict();await offer()
  const room=await meet('invite',null,pc.localDescription)
  ticket=room.host
  el('link').value=location.origin+location.pathname+'#join='+room.invite
  el('share').hidden=false
  try{
    while(!closed){
      await new Promise(resolve=>setTimeout(resolve,800))
      const {answer}=await meet('poll',ticket)
      if(answer){ticket=null;await pc.setRemoteDescription(answer);return}
    }
  }finally{el('share').hidden=true;el('link').value=''}
})
button('copy',async()=>{el('link').select();await navigator.clipboard.writeText(el('link').value);log('Link copied')})
if(invitation){
  restrict();el('join').hidden=false
  el('state').textContent='Invitation to a private two-peer link'
  button('join',async()=>{
    el('join').disabled=true
    const {guest,offer}=await meet('join',invitation)
    await accept(offer);await meet('answer',guest,pc.localDescription)
    el('join').hidden=true
  })
}
button('rpc',async()=>{
  const results=await call(send,welcome())
  const failed=results.find(r=>r.error!==undefined)
  if(failed) throw Error('Remote call: '+failed.error)
  log(peer+' → '+results[2].value+' ('+results[1].value+' bytes, one round trip)')
})
async function show(kind,body){log(peer+' → '+text(await send(kind,body)))}
button('read',()=>show(1,'/name\n/motd'))
button('send',()=>send(2,el('msg').value))
button('pipe',()=>show(3,el('msg').value))
</script>
```

### A disposable meeting point

Click **Invite**. Share the resulting link privately; the first browser to
press **Join** within two minutes can claim it. Both sides grant only the
welcome object. **Leave** closes the channel and drops that grant. Opening a
link alone does not spend it. The fragment is removed before loading the app
and sent only in a same-origin POST. The host keeps a separate polling ticket;
the guest swaps the invitation for a separate answer ticket. Each is random,
short-lived and consumed once its job is done. No database, accounts or cookies. The two-minute window includes signaling;
start fresh if it expires before the host picks up the answer.

Run the included server on loopback. For two devices put it behind a trusted
HTTPS reverse proxy on a dedicated origin and set VEIN_ORIGIN to that exact
origin (no trailing slash). Serve the page and /meet together, disable body
logging and rate-limit the endpoint. The server sees WebRTC descriptions and
is trusted for signaling. The link is bearer authority, not identity proof.
Do not share it publicly. It expires for joining, not for an established call.
The manual and new-tab modes remain full-access lab pairings.

```server
import {randomBytes} from 'node:crypto'
const token=()=>randomBytes(24).toString('base64url')
export function rendezvous(now=Date.now){
  const rooms=new Map()
  function sweep(){for(const [id,r] of rooms) if(now()>=r.until) rooms.delete(id)}
  const timer=setInterval(sweep,10000);timer.unref()
  return ({op,key,description})=>{
    sweep()
    const valid=type=>description?.type===type && typeof description.sdp==='string' && description.sdp.length>0
    if(op==='invite' && valid('offer') && rooms.size<64){
      const host=token(), invite=token()
      rooms.set(host,{offer:description,invite,until:now()+120000})
      return {host,invite}
    }
    if(typeof key!=='string'||key.length!==32) return null
    if(op==='poll'||op==='cancel'){
      const r=rooms.get(key)
      if(!r) return null
      if(op==='cancel'||r.answer) rooms.delete(key)
      return {answer:r.answer??null}
    }
    for(const r of rooms.values()){
      if(op==='join' && r.invite===key){
        delete r.invite; r.guest=token()
        return {guest:r.guest,offer:r.offer}
      }
      if(op==='answer' && r.guest===key && valid('answer')){
        delete r.guest; r.answer=description
        return {ok:true}
      }
    }
    return null
  }
}
const meet=rendezvous()
const origin=process.env.VEIN_ORIGIN || 'http://127.0.0.1:8787'
async function signal(req,res){
  if(req.method!=='POST'||req.headers.origin!==origin||req.headers['content-type']!=='application/json') return res.writeHead(403).end()
  const chunks=[];let size=0
  for await(const chunk of req){
    size+=chunk.length
    if(size>32768) return res.writeHead(413).end()
    chunks.push(chunk)
  }
  const result=meet(JSON.parse(Buffer.concat(chunks)))
  res.writeHead(result?200:410,{'Content-Type':'application/json'}).end(JSON.stringify(result))
}
import {createServer} from 'node:http'
import {readFile} from 'node:fs/promises'
const files=new Map([['/',['index.html','text/html']],['/host.mjs',['host.mjs','text/javascript']],['/vein.wasm',['vein.wasm','application/wasm']]])
import {pathToFileURL} from 'node:url'
if(process.argv[1] && import.meta.url===pathToFileURL(process.argv[1]).href) createServer(async(req,res)=>{
  res.setHeader('Cache-Control','no-store')
  res.setHeader('Referrer-Policy','no-referrer')
  res.setHeader('X-Frame-Options','DENY')
  if(req.url==='/meet'){
    try{await signal(req,res)}catch{if(!res.headersSent)res.writeHead(400).end()}
    return
  }
  const file=files.get(req.url)
  if(!file){res.writeHead(404).end();return}
  try{const body=await readFile(new URL(file[0],import.meta.url));res.writeHead(200,{'Content-Type':file[1]}).end(body)}
  catch{res.writeHead(500).end()}
}).listen(8787,'127.0.0.1',()=>console.log('Open http://127.0.0.1:8787 to invite a peer'))
```

```meetingtest
import {test} from 'node:test'
import assert from 'node:assert/strict'
import {rendezvous} from './serve.mjs'
test('one claim, one answer, one pickup; tickets have separate roles',()=>{
  const meet=rendezvous(), description={type:'offer',sdp:'test'}
  const {host,invite}=meet({op:'invite',description})
  assert.equal(meet({op:'poll',key:invite}),null)
  assert.equal(meet({op:'join',key:host}),null)
  const {guest,offer}=meet({op:'join',key:invite})
  assert.deepEqual(offer,description)
  assert.equal(meet({op:'join',key:invite}),null)
  assert.deepEqual(meet({op:'poll',key:host}),{answer:null})
  const reply={op:'answer',key:guest,description:{type:'answer',sdp:'test'}}
  assert.equal(meet({...reply,key:invite}),null)
  assert.ok(meet(reply).ok);assert.equal(meet(reply),null)
  assert.deepEqual(meet({op:'poll',key:host}),{answer:reply.description})
  assert.equal(meet({op:'poll',key:host}),null)
})
test('cancellation and expiration remove all authority',()=>{
  let now=0; const meet=rendezvous(()=>now)
  for(const reason of ['cancel','expire']){
    const {host,invite}=meet({op:'invite',description:{type:'offer',sdp:'test'}})
    if(reason==='cancel') meet({op:'cancel',key:host});else now+=120000
    assert.equal(meet({op:'join',key:invite}),null)
    assert.equal(meet({op:'poll',key:host}),null)
  }
})
```

## 8. A testable performance target

`VEIN_BENCH=1 node host.mjs` warms up 100 times and times 1,000 sequential
pairs of virtual reads. It includes JS/Wasm copies, UDP loopback, dispatch
and validation in one process; no disk, encryption or WAN. The two-path
request is 23 bytes and the answer is 34 bytes before UDP/IP. One lost
request loses both reads. Retry only idempotent reads with a deadline,
jitter and a retry budget; the lab times out rather than retrying.

To test the hypothesis, serve identical values over 9P2000 on the same
hardware. Measure total time to both values, payload bytes, CPU, and p50/p95
at 0, 20 and 80 ms RTT and several loss rates. Separate connection setup,
cold paths, warm fids, parallel walks and cached reads. Compare equal
reliability and encryption, count failures, and repeat with concurrent
clients. A one-round-trip design can still lose on CPU or bulk throughput.

## 9. From a pair to a network — proposed, not implemented

- **Durable enrollment:** extend the two-peer invite to bind a network ID,
  a rendezvous endpoint and the inviter's authenticated identity. Confirm
  the device on the inviting peer. Delegate identity and channel protection
  to mature libraries; never put private keys in names or invitations.
- **Resolve:** scope `vein://desk/motd` to that network. Cache authorized
  label → peer identity leases with expiry and generation, separately from
  short-lived reachability candidates. Reject collisions until an owner
  resolves them. On revocation, invalidate cached leases and close channels.
  The demo has only the fixed `desk`/`phone` binding, not Internet DNS.
- **Connect:** race direct ICE candidates, then a TURN relay. Prefer an
  authenticated QUIC carrier for native pairs. Keep datagrams independent
  from ordered streams; don't implement another congestion controller.
  A browser cannot expose a system VPN. Native TUN integration would need
  explicit OS permission, routes, per-service ACLs and MTU negotiation.
- **Tunnel:** negotiate an authorized service ID, never an arbitrary dial
  address. Assign a separate reliable stream per open, propagate flow
  control and half-close, bound queues and idle time. The echo plug tests
  binary transparency only. A production datagram path also needs quotas,
  anti-amplification and replay policy. Stateless processing does not mean
  stateless authentication or guaranteed delivery.

Implementation references: [Blood](https://blood-lang.org/),
[Blood 0.0.21](https://github.com/anomalyco/blood/releases/tag/v0.0.21),
[Wasm targets](https://github.com/anomalyco/blood/blob/v0.0.21/docs/targets.md).
Blood is pre-alpha; this is a protocol experiment, not a security boundary.
