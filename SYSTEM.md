# Ambient layers

The client scans terrain, weather and biome in `src/support.rs`. The engine in
`src/runtime.rs` computes the cave and wind volumes. The `music_layers` hook adds
only those loops to Horizon's music manager. Vanilla track selection and volume
stay under game control on every platform. Earlier upstream notes about music
suppression describe the original build.

Run `cargo test --lib` with the pinned SDK at `.horizon/sdk/api`. In a client
check, compare `/ambientsounds status` in a cave and during a storm. Verify that
vanilla music continues and the loops fade when the environment changes.
