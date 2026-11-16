---
"client-sdk-android": minor
---

Add `frameMetadataFeatures` to the video publish options and defaults, to declare the per-frame metadata (user timestamp, frame id, user data) that a published video track already carries in its packet trailer; it defaults to none, and matches `frame_metadata_features` in the Rust and Python SDKs and `frameMetadata` in the JavaScript SDK.
