There are some "global functions" that creators can call using the SDK. The most common case is the use of the ["Restricted Actions" functions](https://docs.decentraland.org/creator/scenes-sdk7/interactivity/player-avatar#restrict-locomotion) imported from `'~system/RestrictedActions'` in scenes, like `movePlayerTo()` to reposition the player inside the scene.

Those functions are normally RPC that are called from the SDK and executed in the Explorer itself.

When modifying (or adding) a restricted action or any other of the RPC API functions, the pertinent protobuf file must be changed in the protocol at https://github.com/decentraland/protocol/tree/main/proto/decentraland/kernel/apis .

After that change is done, by just updating the protocol package in js-sdk-toolchain the change will be exposed to creators.

Something to keep in mind is that many of those RPC API functions belong to the `js-runtime` package realm, so in order to be able to test the change properly from an js-sdk-toolchain test PR, you will have to install both the sdk AND the js-runtime package from your sdk PR into your test scene. Those 2 packages are exposed and updated in the CI message in your PR, example: https://github.com/decentraland/js-sdk-toolchain/pull/1271#issuecomment-3715673117

Example of implementation on the Explorer side (Foundation's Unity Explorer):
- JS Entrypoint: https://github.com/decentraland/unity-explorer/blob/3b34782b31e252eb9da4513079f7c010540b327e/Explorer/Assets/StreamingAssets/Js/Modules/RestrictedActions.js#L4-L24
- RPC Function wrapped: https://github.com/decentraland/unity-explorer/blob/3b34782b31e252eb9da4513079f7c010540b327e/Explorer/Assets/DCL/Infrastructure/SceneRuntime/Apis/Modules/RestrictedActionsApi/RestrictedActionsAPIWrapper.cs#L27-L44
- RPC Function implementation: https://github.com/decentraland/unity-explorer/blob/3b34782b31e252eb9da4513079f7c010540b327e/Explorer/Assets/DCL/Infrastructure/CrdtEcsBridge/JsModulesImplementation/RestrictedActions/RestrictedActionsAPIImplementation.cs#L57-L85