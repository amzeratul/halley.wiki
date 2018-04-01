# Overview
Data files that are accessed by the game are called **Resources**. They are typically loaded from physical files on the hard drive, called **assets**, which reside under the **/assets** folder, and are imported by either **halley-cmd** or **halley-editor** (see [[Importing Assets]]).

# Types of resources
Halley comes with out-of-the-box support for the following resource types:

* **Texture**: Images loaded as textures to the video card. _Should be stored under /assets_src/image_
* **SpriteSheet**: A collection of sprites within a texture (see [[Sprites]]). _Should be stored under /assets_src/spritesheet_
* **SpriteResource**: A resource representing a single sprite in a texture (see [[Sprites]]). _Should be stored under /assets_src/image_
* **Animation**: Animation definition, used to animate sprites (see [[Animation]]). _Should be stored under /assets_src/animation_
* **MaterialDefinition**: Material definition, used to define how Sprites are drawn (see [[Materials]]). _Should be stored under /assets_src/material_
* **ShaderFile**: A file containing shader data, used by Materials. _Should be stored under /assets_src/shader_
* **BinaryFile**: A general-purpose binary file. _Should be stored somewhere inside /assets_src_
* **TextFile**: A general-purpose ASCII or UTF-8 text file. _Should be stored somewhere inside /assets_src_
* **ConfigFile**: A configuration file, read as YAML and imported as binary (see [[Config Files]]). _Should be stored under /assets_src/config_
* **AudioClip**: A sound effect or music track (see [[Audio Clips]]). _Should be stored under /assets_src/audio_
* **Font**: A vector or bitmap font, loaded as a vector field (see [[Fonts]]). _Should be stored under /assets_src/font_