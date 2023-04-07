Dream Textures lets you use Stable Diffusion as a render engine, with a powerful node-based system.

Project files are provided for many of the guides on this page.

# Setup

## Project File: [starter.blend](sample_projects/starter.blend)

## Scene Configuration

To start, change the *Render Engine* for your scene to *Dream Textures*

![](assets/render_engine/engine.png)

Next, create a new node tree in the *Render Properties* tab.

In the *Color Management* panel, change the *Display Device* to *None*. This will ensure the colors of your generated image stay the same.

![](assets/render_engine/display_device.png)

Next, change the *Output Properties* resolution to a more reasonable default size, such as 512x512.

![](assets/render_engine/format.png)

## Editing the Node Tree
Change one of your workspaces to the *Dream Textures Node Editor* space.
This is where you will create your node trees.

![](assets/render_engine/workspace.png)

Select your node tree in the top bar, and add some nodes!

> **Note**
> Every node tree *must* have a *Group Output* node. The first output should be the final image. It should be the same size as the configured *Output Properties* size.

![](assets/render_engine/nodes.png)

## Rendering

That's all you need to get started. Hit render to evaluate the node tree and produce an image.

![](assets/render_engine/render.png)

The scene will start to render. The name of the currently executing node is shown at the top of the render window.

![](assets/render_engine/render_process.gif)

Congrats, you rendered your first scene! Check out some of the other examples below.

# Nodes

TODO