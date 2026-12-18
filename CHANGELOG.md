# Changelog

All notable changes to this project are documented here. It is generated from
[Conventional Commits](https://www.conventionalcommits.org) by
[git-cliff](https://git-cliff.org) — do not edit it by hand.

## [0.2.6](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.2.5...v0.2.6) — 2026-12-18

### ⚡ Performance

- Cache device kind sort keys ([`5298636`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/5298636c54c7eb03645131a8d3ea5275eba40141))

### 🧪 Tests

- Remotes list includes gitea-microlab ([`83a01ff`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/83a01ffb1b4ebf5dca5fa3f4d746a23a49f04b77))

### 📦 Dependencies

- Nightly cargo update 2026-12-18 ([`5ec4ebd`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/5ec4ebd98158c0a6a2d3c9b64eaf712091da4b9a))
- Nightly cargo update 2026-12-16 ([`7732293`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/773229311dba2930add22387c4ed856f59604d23))
- Nightly cargo update 2026-12-15 ([`d04aada`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/d04aadaab8fe08385bfb4c0cb4cef166dd6c4b4a))
- Nightly cargo update 2026-12-14 ([`bebb0c8`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/bebb0c8e6d47a074d6d52b5fa1b6e93b06840281))
- Nightly cargo update 2026-12-12 ([`1147baf`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/1147bafbd6d07a047f7d16bbc78342b75ed7dc3a))
- Nightly cargo update 2026-12-11 ([`b823e01`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/b823e01e8832ad6248d7e134d0593d7f783902b9))
- Nightly cargo update 2026-12-10 ([`3bcfd7a`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/3bcfd7a2ee72440460dd9079306ddd6686f1b42a))

### 📦 Build

- Add gitea-microlab remote to justfile and remotes script ([`915cebd`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/915cebd9e540de0d8777bb9eba7c8e4e212d71ff))

### 🔄 CI and release

- Bump actions/setup-java from 5 to 6 ([`d9451d2`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/d9451d21ad46809cce1a9b797970bd08771538eb))
- Cancel superseded runs (concurrency group) ([`5ad4cce`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/5ad4cce61422451c922228bc2c2c03480eae3a03))

### 🔧 Chores

- **license:** Dual license under MIT OR Apache-2.0 ([`0a25f63`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/0a25f63cf3b8117474f8cbfd905e1eb3693be5ca))

## [0.2.5](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.2.4...v0.2.5) — 2026-12-09

### 🐛 Bug fixes

- **capture:** A scene capture no longer sends Play after the launch, which toggled the transport off ([`3a39bc8`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/3a39bc81ca8fa5c907d2b40cb2dbd0a209e87ef3))
- **deny:** Ignore RUSTSEC-2026-0543 for transitive chrono ([`9fe8ae3`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/9fe8ae3c9bf43bd1e65d87c482c7f9f211c9d662))

### 📦 Dependencies

- Nightly cargo update 2026-12-09 ([`17051ac`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/17051acbb91019b70f2c94e130753c527b485e95))
- Nightly cargo update 2026-12-05 ([`5bfb758`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/5bfb758af337229423d7df6e3e207958184b8618))
- Nightly cargo update 2026-12-03 ([`947b70e`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/947b70ebd69c41aae44d597596246ee0c53b0976))
- Nightly cargo update 2026-12-01 ([`c5875a4`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/c5875a4ea8eadecf5bc353b3384d58a8ff4e1b22))
- Nightly cargo update 2026-11-27 ([`e1b756b`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/e1b756b2cb89248b8faec5c78d2fccbeb89827b5))
- Nightly cargo update 2026-11-26 ([`8dab28b`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/8dab28bbdafa827508efc095aa88bb40dfcbdec5))
- Nightly cargo update 2026-11-24 ([`e9bfd17`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/e9bfd1704103992707fdd0cc8a33524eca1f1505))
- Nightly cargo update 2026-11-17 ([`c56f3d4`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/c56f3d48357e18d1b04efc660d1cc9373f61d6aa))
- Nightly cargo update 2026-11-14 ([`274999e`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/274999e46d0c11a28fac51b9b8b0cd62a2ed1955))
- Nightly cargo update 2026-11-13 ([`c4449f6`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/c4449f61f57a3334a2cb0bff6550d83478bed957))

### 🔄 CI and release

- Exempt the Codeberg mirror from the workflow parity tests ([`3566b6c`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/3566b6c41c3b481884812d3b1a859cb248e7c101))
- Skip the Git LFS pre-push check when mirroring to Codeberg ([`318a38b`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/318a38b18a58b9d949948bc464c4e3619e25e494))
- Mirror the default branch and tags to Codeberg ([`56866d6`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/56866d685678699098059026d4d235dea4bbf6a9))
- Run macOS nightly in macos.yml, not on every push ([`fb53169`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/fb531694ea81379bf2bbe7182ca57255ab1689f3))
- Move the nightly failure notice into scripts/ci/notify_failure.nu ([`88446db`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/88446db4b4fdc263a9856cd474d515b337494b4d))
- Open an issue when the nightly fails; fix header comment ([`5bbb4f8`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/5bbb4f835dc4f20c4ecddcd67219916cd6ba310d))

## [0.2.4](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.2.3...v0.2.4) — 2026-11-13

### ♻️ Refactor

- Split bridge/server.rs into server/{mod,helpers,prompts,testkit} and one tools module per area ([`54b1999`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/54b19992c1183880c8c5038338ade7f6210ef63c))

### 🧪 Tests

- Bump rebuilds the bundled extension and the gate checks the fuzz crate, both covered by nu tests ([`1d8dd21`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/1d8dd21145061b87e2a8c3b84b5b3157dd0f9f74))

## [0.2.2](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.2.1...v0.2.2) — 2026-11-12

### 📚 Documentation

- Crates.io downloads badge ([`09f1dc6`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/09f1dc611242c09e6d9c399206f00c01c009ec9f))
- README lists every tool group, the arrangement flow and the bump step ([`10dfd98`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/10dfd98d0ae23735d16f17129db6de0ff02f6e55))

## [0.2.1](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.2.0...v0.2.1) — 2026-11-12

### 🧪 Tests

- Live test for composing, chains, meters and recording ([`d009ed5`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/d009ed5849e10df507298b46a1d393309a0f0744))

## [0.2.0](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.1.2...v0.2.0) — 2026-11-12

### ✨ Features

- **bridge:** Replies to set_track, set_scene and set_device_param wait until Bitwig shows the change ([`b4b22dc`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/b4b22dc551d2fb96f33968558ee0f4be762d8cbf))
- Record_arrangement, record_automation; tool cap 60; docs ([`b8a6aab`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/b8a6aab47a8558a93355942935f7d113ffa09370))
- Get_meters, effects on single drum pads (extension rebuilt) ([`98e9780`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/98e978041fe40938489f2f24af2101ee947bcd05))
- Write_melody, insert_chain, create_return, master_chain ([`e5f4d91`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/e5f4d91c9e9920b99ef402d47a1417a92fd22f94))
- Copy_clip (varied copies into other scenes) and build_song (sections of the song plan) ([`631ccbd`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/631ccbd987a936bbd69fda64f84a969604df50f1))
- Get_project summary by default (detail:true for all); set_device_params ([`23fb1d0`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/23fb1d027b74b96e75ada57c444b87beca7edf71))
- Status reports server_version; bump rebuilds the bundled extension ([`47d9a88`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/47d9a88ea5606d6b86f87c3d84e193259565fa41))

### 🐛 Bug fixes

- **fuzz:** Decode_osc uses the osc:: module paths ([`1d3e9f8`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/1d3e9f86e734c4ab48d59f0eb4496516b227f23c))
- Capture records the master pair at full level; params, devices, hints ([`95ef359`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/95ef359dfdfd9dbdb9e1daf4030aeae281aceaf6))

### 🔄 CI and release

- Quality gate compiles the fuzz targets ([`3b03063`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/3b03063d230422239db378342933e24ddac46c2b))

## [0.1.2](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.1.1...v0.1.2) — 2026-11-12

### ✨ Features

- **sound:** Build_drum_kit, list_devices and a guide to Bitwig's devices ([`a5f3baa`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/a5f3baae447b413bd320799a72679fee88ba1f26))
- **export:** MIDI files, audio capture with loudness, save and export dialogs ([`3d7e47c`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/3d7e47c2ff7e27e43e00153aee26ae4fcac361b6))
- **hardware:** Synthazia-hardware 0.0.4 with the Behringer 2600 profile ([`43a2345`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/43a23452ae15fbe1f44f2f49769ad7a56e0afdd7))
- **compose:** Music theory and composing tools, record_clip, song plan ([`b7a7460`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/b7a746039a86f55c1c24b7b5a91ba382fc6ff979))

### 🐛 Bug fixes

- Sends in dB, presets by name, fresh names, full device lists, kit result ([`ceedf80`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/ceedf806edcdfa0c05c5f1236c353c8ccdc86cf7))
- **server:** One tool call at a time; Bitwig 6 preset tab ([`858afc5`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/858afc5f0f21dc5e3a1e1029731269b185942043))
- **drums:** Pads land on their key; list_devices stays small ([`b29e703`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/b29e7034ff7073339ef358425e31a724e23831c2))
- **browser:** Reset filters before searching; list devices on a normal track ([`10d7155`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/10d7155204762aea68385d849cab1902d6a27341))
- **notes:** Read_notes keeps every note across clip and grid changes ([`7d988c7`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/7d988c7c8d8c9f4b1d819cba614ea8936157cca2))
- **extension:** Own TCP server, real track lookup, values that apply ([`5432096`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/543209677c39feb36bf2db2d8c221139915c60a2))

### 📚 Documentation

- The 2600 profile in the README ([`04a946e`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/04a946eaeb67d12e50b0e95675bec995504916f1))

### 📦 Dependencies

- Nightly cargo update 2026-11-11 ([`e8d5477`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/e8d5477f28b377282b30cf323470909376ad0a35))

### 🔄 CI and release

- Bump workflow actions ([`d9f7400`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/d9f74007a628a8a90081ff93d2a086f568af0231))

### 🔧 Chores

- Align with the project rules ([`7bdf028`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/7bdf0283dcfb9429702621e5a98dd328637ad741))
- Ignore images in the repo root ([`30dd268`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/30dd2680bfe3a2686c2a5f24e1e09f2d77cb9089))

## [0.1.1](https://github.com/sorinirimies/bitwig-mcp-rs/compare/v0.1.0...v0.1.1) — 2026-11-11

### ✨ Features

- **extension:** Bundle the Bitwig extension in the binary and install it ([`a045bba`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/a045bba3418005961fb6d48f529b4eb9f3a45022))

### 🐛 Bug fixes

- **bridge:** Name the controller as Bitwig lists it in the connection error ([`8bc203d`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/8bc203d389f3184dcab0fbce1b6c53da15bffc78))

### 🔄 CI and release

- **secrets:** Ignore the extension API jar checksum, a gitleaks false positive ([`1d7f65f`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/1d7f65fc35c48c23fc3785a86cdabb91619cf35c))

## [0.1.0](https://github.com/sorinirimies/bitwig-mcp-rs/releases/tag/v0.1.0) — 2026-11-11

### ✨ Features

- **hardware:** Use the published synthazia-hardware crate, add SysEx ([`7285ec0`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/7285ec0c10c169b8d9c173e3fcd687a65be86b83))
- **hardware:** Built-in profiles for Behringer Model D, Crave, CAT, Wasp, Edge, Solina ([`b1a1880`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/b1a188078e939432c2dea0b0e8efe9ccab0e6e6e))
- **bridge:** Own Bitwig extension with a JSON/TCP protocol and a name-based tool set ([`a35f1a4`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/a35f1a4af9923e2b03f8806d05068655686c2536))
- MCP server for Bitwig Studio over DrivenByMoss OSC ([`f49393a`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/f49393ad40e5769f47f833369c222d17d8877ce8))
- Initial project scaffold ([`20df4de`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/20df4de3cc902d27fc1effdfc675d7dbfc5e00dc))

### 🔄 CI and release

- **gitea:** Publish the crate to crates.io from the Gitea release ([`8b226ee`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/8b226ee341433990b5b1feed9ae9aff1a61bf052))
- Bump softprops/action-gh-release from 2 to 3 (#2) ([`25b5451`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/25b5451942150880ff984cecf77f9e943eb3041c))
- Build the Bitwig extension in CI and ship it with every release ([`9eaaaba`](https://github.com/sorinirimies/bitwig-mcp-rs/commit/9eaaaba11f581812860cf519ec88b94fe2d8921d))


