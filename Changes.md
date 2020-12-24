This page will discuss all the changes between CTM and CTMF.

# Resource Pack Changes

* The `"layer"` property in CTM texture metadata has been changed. `"TRIPWIRE"` is no longer an option, and the default layer is now `"DEFAULT"` instead of `"SOLID"`. This new layer indicates that the texture should render in the same layer as the block. For example, if the glass texture is replaced with a CTM texture, not setting the layer will still let the glass look correct. Since the glass block's layer is `"CUTOUT"`, the CTM texture will also render in that layer.

* A new `"extra"` property for texture metadata has been added: `"untransform": [boolean]`. This property is set to `false` by default and is only read by connecting texture types. Setting the property to true will make quads' UVs unreflected and derotated before further transformations are applied to them later in the pipeline. The original CTM always derotates (but not unreflects) quads when processing connected texture types. This option was added to maintain feature parity with CTM. It could be useful when, for example, untransformed UVs are required for a specific connected texture but overriding an entire model that uses that texture and rotates/relfects UVs is undesirable.

# Code Changes

* Obviously, all usage of Forge API code has been removed and replaced with either new, manually written code, or Fabric API code. This is the reason behind the `"layer"` property change, as the Fabric Rendering API does not support certain layers. The way that the Fabric Rendering API works, in comparison to Forge's Rendering API, should also make parts of the code more efficient. CTMF's rendering is entirely based on the Fabric Rendering API and therefore is completely compatible with it, but is not compatible with mods that do not support it, such as Optifine (through OptiFabric).

* The public facing API has received a few changes. Other mods can interact with CTMF through the two registry classes. `TextureTypeRegistry` lets users add new texture types, while `OffsetProviderRegistry` allows users to register conditional texture offsets. This registry is only used for the `"RANDOM"` and `"PATTERN"` texture type, but other mods can access it for other purposes. Since both classes are interfaces, an instance can be retrieved by accessing the `INSTANCE` field. For example, `TextureTypeRegistry.INSTANCE` will retrieve an instance of the registry for texture types. This registry style was chosen for consistency, as it is the same one that is used in Fabric API.

* Many classes and packages have been renamed to either be consistent with Fabric API, provide more information, or help with organization.