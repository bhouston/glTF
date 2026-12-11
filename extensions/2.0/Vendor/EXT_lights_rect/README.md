<!--
Copyright 2026 Ben Houston
SPDX-License-Identifier: CC-BY-4.0
-->

# EXT_lights_rect

## Contributors

* Ben Houston, [@bhouston](https://github.com/bhouston)

## Status

Draft

## Dependencies

Written against the glTF 2.0 specification.

## Overview

This extension defines rectangular area lights for glTF 2.0. A rectangular light emits from a finite surface, allowing its dimensions and optional emission texture to affect illumination and reflections. A light may also cast shadows.

As in [KHR_lights_punctual](../../Khronos/KHR_lights_punctual/README.md), nodes reference shared light definitions to place light instances in a scene. Rectangular lights and punctual lights contribute independently when both extensions are present.

## Defining Lights

Lights are defined in the `lights` array on the top-level `extensions.EXT_lights_rect` object. Each entry defines a rectangular emitter and **MUST** specify its width and height. The following example defines a textured light that casts shadows.

```json
{
    "asset": { "version": "2.0" },
    "extensionsUsed": [ "EXT_lights_rect" ],
    "extensions": {
        "EXT_lights_rect": {
            "lights": [
                {
                    "name": "Display panel",
                    "width": 2.0,
                    "height": 1.0,
                    "intensity": 250.0,
                    "map": 0,
                    "castsShadow": true
                }
            ]
        }
    },
    "nodes": [
        {
            "translation": [ 0.0, 2.0, 3.0 ],
            "extensions": {
                "EXT_lights_rect": { "light": 0 }
            }
        }
    ],
    "scenes": [ { "nodes": [ 0 ] } ],
    "scene": 0,
    "textures": [ { "source": 0 } ],
    "images": [ { "uri": "display.png" } ]
}
```

## Adding Light Instances to Nodes

A node instantiates a light by adding `extensions.EXT_lights_rect.light`, a zero-based index into the top-level extension's `lights` array. The index **MUST** reference an existing light. A light definition may be instantiated by more than one node.

The light is centered at the node's world position. Its rectangle lies in the local XY plane, with its width along X and height along Y. The emitting side faces local -Z. The node's global transform **MUST** allow extraction of a rotation using the conditions defined for a glTF [camera view matrix](../../../../specification/2.0/Specification.adoc#view-matrix). Apply that rotation to the emitter's local axes. Inherited scale may affect the world position of the node, while the emitter's width, height, and luminance remain as authored.

Assets using this extension **MUST** list it in `extensionsUsed`. If the asset requires these lights to be rendered as intended, it **MUST** also list the extension in `extensionsRequired`. A client that ignores the optional extension omits the corresponding lights.

## Light Properties

| Property | Description | Required |
|:---------|:------------|:---------|
| `name` | User-defined name of the light. | No |
| `color` | RGB multiplier in linear space. Each component is in the range [0, 1]. | No, default `[1.0, 1.0, 1.0]` |
| `intensity` | White-source luminance in candela per square metre (cd/m²). Must be nonnegative. | No, default `1.0` |
| `width` | Full width in metres. Must be greater than zero. | Yes |
| `height` | Full height in metres. Must be greater than zero. | Yes |
| `map` | Index of an emission texture in the glTF `textures` array. | No |
| `castsShadow` | Whether scene geometry occludes the light's direct contribution. | No, default `false` |

### Light Emission

At each point on the rectangle, luminance is direction-independent over the front hemisphere and zero over the rear hemisphere. The emitted linear RGB is `intensity` multiplied by `color` and the emission texture's linear RGB value at that point, component by component. For a uniform white emitter, the total luminous flux in lumens is `π × intensity × width × height`. The extension defines illumination without an associated visible surface. An asset may add mesh geometry to depict a fixture.

### Emission Texture

If present, `map` **MUST** reference an existing glTF texture. Interpret its RGB channels with the sRGB transfer function and use the resulting linear values. Ignore the alpha channel. An omitted `map` is equivalent to RGB `[1.0, 1.0, 1.0]` across the entire surface.

The image covers the emitter once, with the glTF texture origin at the top left as viewed from the emitting side. In local coordinates, `(u, v) = (0, 0)` is `(+width/2, +height/2, 0)` and `(1, 1)` is `(-width/2, -height/2, 0)`. Thus `u` increases toward -X and `v` toward -Y. Direct sampling of the source follows the texture's minification and magnification filters, with edge clamping regardless of the texture's wrap modes.

### Shadows

When `castsShadow` is `true`, the light's direct contribution **MUST** account for occlusion by scene geometry between the emitter and receiver. Implementations may estimate this visibility. When `castsShadow` is `false` or omitted, use the unoccluded contribution. The shadow algorithm and its settings are implementation choices.

## Implementation Notes

One real-time shading method approximates the material BRDF with Linearly Transformed Cosines (LTCs) and integrates the resulting distribution over the rectangular emitter. Section 6 of the LTC paper describes a texture lookup based on the projected form factor and a Gaussian-prefiltered mip chain. An LTC renderer can build that chain at load time from the decoded source image, filtering in linear light with edge clamping. It can cache the derived texture separately from the original and have it ready before the emitter's first lighting evaluation. The asset stores the ordinary glTF source texture reference. The derived Gaussian chain belongs to the implementation.

A renderer may approximate shadows with a square perspective shadow map centered on the emitter and aimed down its local -Z axis, with local +Y as up and a full field of view of 120° (2π/3 radians). The renderer chooses near and far distances. For this approximation, a receiver outside the shadow frustum keeps its unshadowed area-light contribution. The map samples visibility from one point, so it does not reproduce the penumbra of a finite emitter. Renderers may use methods that account for more of the emitter, including ray-traced visibility.

## JSON Schema

* [glTF.EXT_lights_rect.schema.json](schema/glTF.EXT_lights_rect.schema.json)
* [node.EXT_lights_rect.schema.json](schema/node.EXT_lights_rect.schema.json)
* [light.schema.json](schema/light.schema.json)

## References

* [Real-Time Polygonal-Light Shading with Linearly Transformed Cosines](https://eheitzresearch.wordpress.com/415-2/), Eric Heitz, Jonathan Dupuy, Stephen Hill, and David Neubelt, ACM SIGGRAPH 2016.
* [Combining Analytic Direct Illumination and Stochastic Shadows](https://eheitzresearch.wordpress.com/705-2/), Eric Heitz, Stephen Hill, and Morgan McGuire, ACM SIGGRAPH Symposium on Interactive 3D Graphics and Games 2018.
* [Rectangular light shadow-map discussion](https://github.com/mrdoob/three.js/issues/14161), three.js issue #14161.
* [EXT_lights_area draft](https://github.com/KhronosGroup/glTF/pull/2525), a related proposal for rectangular and disk emitters. This draft focuses on rectangular emitters with optional emission textures and shadows.
