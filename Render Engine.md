Dream Textures lets you use Stable Diffusion as a render engine, with a powerful node-based system.

# Guides
Below are the available guides on this page. Project files are provided for each of them.
## [[Render Engine Setup]]
Learn how to setup the render engine, and create your first node tree.

## [[Hand Posing]]
Learn how to use multiple ControlNet models to influence the result.

## [[Grease Pencil]]
Turn simple sketches into photorealistic images with Grease Pencil and ControlNet.

# Demo Scenes
Some of the official demo scenes found on [blender.org](https://www.blender.org/download/demo-files/#cycles) have been converted to use the Dream Textures render engine.
This can provide a good base for comparing the output of this engine against Cycles.

## Classroom
### [classroom.zip](demo_scenes/classroom.zip)
<table>
<tr>
    <th>Segmentation</th>
    <th>Depth</th>
    <th>Result</th>
    <th>Cycles Baseline</th>
</tr>
<tr>
<td>

![](assets/render_engine/demo_scenes/classroom/seg.png)

</td>
<td>

![](assets/render_engine/demo_scenes/classroom/depth.png)

</td>
<td>

![](assets/render_engine/demo_scenes/classroom/result.png)

</td>
<td>

![](assets/render_engine/demo_scenes/classroom/cycles.png)

</td>
</tr>
</table>

## Car Demo
### [bmw27.blend](demo_scenes/bmw27.blend)
<table>
<tr>
    <th>Depth</th>
    <th>Result</th>
    <th>Cycles Baseline</th>
</tr>
<tr>
<td>

![](assets/render_engine/demo_scenes/bmw_27/depth.png)

</td>
<td>

![](assets/render_engine/demo_scenes/bmw_27/result.png)

</td>
<td>

![](assets/render_engine/demo_scenes/bmw_27/cycles.jpg)

</td>
</tr>
</table>

# Nodes
The available nodes are grouped into the following categories.
* [Group](#group)
* [Pipeline](#pipeline)
* [Annotations](#annotations)
* [Input](#input)
* [Utilities](#utilities)

## Group
Nodes for managing inputs and outputs.

### Group Input
<img src="assets/render_engine/nodes/group/group_input.png" width="300" />

Provides access to the input values for the node tree. Configure the inputs in the sidebar.
Values can be provided to the inputs from the *Render Properties* panel.

<table>
<tr>
<td>

![](assets/render_engine/nodes/group/inputs_sidebar.png)

</td>
<td>

![](assets/render_engine/nodes/group/inputs_values.png)

</td>
</tr>
</table>

### Group Output
<img src="assets/render_engine/nodes/group/group_output.png" width="300" />

The first output *must* be an image that matches the *Output Properties* resolution.
For example, if your scene is set to render 512x512, the first socket must provide a 512x512 image.

Any other outputs will be included as extra metadata. For example, the output of a *Random Seed* node could be connected as a second output so the seed can be found after a render.

![](assets/render_engine/nodes/group/render_metadata.png)

## Pipeline
Nodes for executing ML tasks.

### Stable Diffusion
<img src="assets/render_engine/nodes/pipeline/stable_diffusion.png" width="300" />

Generate an image with a particular model. Multiple [ControlNet](#controlnet) node outputs can be connected to the *ControlNets* input. All connected controls will influence the image.

For further information on the options available, see [[Image Generation]].

### ControlNet
<img src="assets/render_engine/nodes/pipeline/control_net.png" width="300" />

Creates a ControlNet model to use with a *Stable Diffusion* node.

#### Inputs
* Model - The ControlNet model to use
* Control Source - Either a *Collection* or an *Image*
* Annotation Type - When using a *Collection* as the source, specify the type of control image this model expects
* Collection - The collection to render the annotation for
* Image - An pre-rendered image to use as the control, see [Annotation Nodes](#annotation-nodes)
* Conditioning Scale - The strength of this control

#### Outputs
* Control - The ControlNet configuration, can be passed to a [Stable Diffusion](#stable-diffusion) node

## Annotations
Generate images that can be used as input to [ControlNet](#controlnet) nodes.

### ADE20K Segmentation Map
<img src="assets/render_engine/nodes/annotations/ade20k.png" width="300" />

Generates a segmentation map from the given collection or the entire scene.

> Intended to be used with the [lllyasviel/sd-controlnet-seg](https://huggingface.co/lllyasviel/sd-controlnet-seg) model.

The class to use for a particular object can be set from the *Object Properties* panel.

![](assets/render_engine/nodes/annotations/ade20k_panel.png)

### Depth Map
<img src="assets/render_engine/nodes/annotations/depth.png" width="300" />

Generates a depth map from the given collection or the entire scene.

> Intended to be used with the [lllyasviel/sd-controlnet-depth](https://huggingface.co/lllyasviel/sd-controlnet-depth) model.

### OpenPose Map
<img src="assets/render_engine/nodes/annotations/openpose.png" width="300" />

Generates an OpenPose map from the given collection or the entire scene.

> Intended to be used with the [lllyasviel/sd-controlnet-openpose](https://huggingface.co/lllyasviel/sd-controlnet-depth) model.

Bone types can be detected from their name. If the wrong bone is being detected, or a bone is missing, set the type in the *Bone Properties* panel when in *Pose Mode*.

![](assets/render_engine/nodes/annotations/openpose_panel.png)

### Viewport Color
<img src="assets/render_engine/nodes/annotations/viewport_color.png" width="300" />

Renders the scene as seen from the 3D Viewport.

> **Warning**
> A *3D Viewport* editor must be open for this node to succeed.

## Input
Nodes for creating and accessing input values.

### Collection
<img src="assets/render_engine/nodes/input/collection.png" width="300" />

References a collection in the scene.

### Image File
<img src="assets/render_engine/nodes/input/image_file.png" width="300" />

Opens the image at *Path* using *OpenImageIO*.

> **Note**
> This node is only available in Blender 3.5+

### Image
<img src="assets/render_engine/nodes/input/image.png" width="300" />

Passes the pixels of the selected image datablock.

### Integer
<img src="assets/render_engine/nodes/input/integer.png" width="300" />

Passes the selected integer value to the next node.

### Render Properties
<img src="assets/render_engine/nodes/input/render_properties.png" width="300" />

Provides access to information about the render settings.

#### Outputs
* Resolution X - The output width
* Resolution Y - The output height
* Output Filepath - The path to the folder frames are saved to
* Frame - The current frame number

### String
<img src="assets/render_engine/nodes/input/string.png" width="300" />

Passes the input string value to the next node.

## Utilities
Provides nodes for helpful operations like math, image manipulation, etc.

### Clamp
<img src="assets/render_engine/nodes/utilities/clamp.png" width="300" />

Restricts a value to be within certain bounds.

#### Inputs
* Value - A number or image channel to clamp
* Min - The lowest allowed value
* Max - The highest allowed value

#### Outputs
* Result - The *Value* clamped between the *Min* and *Max*

### Combine Color
<img src="assets/render_engine/nodes/utilities/combine_color.png" width="300" />

Creates a full color image from the RGBA channels.

#### Inputs
* Red - The red channel of the image
* Green - The green channel of the image
* Blue - The blue channel of the image
* Alpha - The alpha channel of the image

#### Outputs
* Color - The final image with the channels combined

###  Compare
<img src="assets/render_engine/nodes/utilities/compare.png" width="300" />

Checks a value against a condition.

#### Inputs
* Operation - The comparison to make, such as *Less Than*, *Equal*, etc.
* A - The left side of the comparison
* B - The right side of the comparison

#### Outputs
* Result - A boolean value indicating whether the value matched the condition

###  Crop Image
<img src="assets/render_engine/nodes/utilities/crop_image.png" width="300" />

Extracts part of an image given a bounding box.

#### Inputs
* Image - The image to crop
* X - The left edge of the crop area
* Y - The top edge of the crop area
* Width - The width of the crop area
* Height - The height of the crop area

#### Outputs
* Cropped Image - The image cropped to the bounding box

### Frame Path
<img src="assets/render_engine/nodes/utilities/frame_path.png" width="300" />

Finds the output path for a given frame.

#### Inputs
* Frame - The frame number to get

#### Outputs
* Frame Path - The path to the output image at that frame

### Join Images
<img src="assets/render_engine/nodes/utilities/join_images.png" width="300" />

Stacks images across the given axis.

#### Inputs
* Axis - Whether to stack *Horizontal* or *Vertical*
* A - The left/top iamge
* B - The right/bottom image

#### Outputs
* Joined Images - The combined image, with the combined size of *A* and *B*

### Math
<img src="assets/render_engine/nodes/utilities/math.png" width="300" />

Perform common math operations.

> **Note**
> Math is not restricted to just numbers. Use the *Math* node to combine strings, images, and other data types.

#### Inputs
* Operation - The math operation to perform
* A - The left operand
* B - The right operand

#### Outputs
* Value - The result of the math operation

### Random Seed
<img src="assets/render_engine/nodes/utilities/random_seed.png" width="300" />

Gets a random positive integer to seed [Stable Diffusion](#stable-diffusion).

> **Note**
> Prefer this node over [Random Value](#random-value) for generating seeds, as *Random Value* can only cover half of the possible values this node can produce.

### Random Value
<img src="assets/render_engine/nodes/utilities/random_value.png" width="300" />

Gets a random value within the provided bounds.

> **Note**
> Prefer [Random Seed](#random-seed) for generating seed values, as this node can only produce half of the possible seed values.

#### Inputs
* Data Type - The type of number to generate
* Min - The lowest allowed value
* Max - The highest allowed value

#### Outputs
* Value - The randomly generated value

### Replace String
<img src="assets/render_engine/nodes/utilities/replace_string.png" width="300" />

Performs a find and replace on the given string.

#### Inputs
* Data Type - The type of number to generate
* Min - The lowest allowed value
* Max - The highest allowed value

#### Outputs
* Value - The randomly generated value

## 