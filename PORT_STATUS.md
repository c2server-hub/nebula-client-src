# Port status

- Port target: Minecraft 26.2, Fabric, Java 25; OpenGL only.
- Updated Loom, Loader, Fabric API, Java release, Fabric metadata, GUI extraction, level render events, pipelines, and 52 Java files.
- SDF custom attributes write via `VertexFormatElement.offset()`; the latest `gradlew build` passes on Java 25.
- Before that offset fix, the client reached OpenGL, initialized 46 modules, and compiled 18/18 GPU pipelines. Post-fix visuals were not rechecked.
- Remaining: uppercase legacy Minecraft model/texture paths fail 26.2 validation. Unregistered immersion/aura and energy/beam drafts remain in source but are excluded pending their missing manager/category/pipeline wiring.
