# Vein

Vein is an experimental peer-to-peer protocol written in [Blood](https://blood-lang.org/). It combines named resources, one-use invitations, and capability-based RPC over UDP and WebRTC.

**[Read the protocol and run the source in Vein.md](Vein.md)**

## Try it

With Blood 0.0.21, Clang 16+, `wasm-ld`, and Node.js 22+ installed:

```sh
./Vein.md          # Build, test, and run the UDP demo
./Vein.md --serve  # Build and start the browser demo
```

Open <http://127.0.0.1:8787>, click **Invite**, open the link in a second tab, and click **Join**. The invitation shares a read-only welcome message, not access to your machine.

Edit [Vein.md](Vein.md), not the files it generates. See the [backlog](todo.md) for planned features.
