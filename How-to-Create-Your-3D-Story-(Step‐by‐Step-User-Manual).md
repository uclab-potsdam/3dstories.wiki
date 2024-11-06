# How to Create Your 3D Story (Step-by-Step User Manual)

## Preparing the Model

1. Find a 3D object you want to tell a story about.
2. Scan the object using a modern tool (e.g., Artec 3D) or an app (e.g., RealityScan).
* You can also check the [Sketchfab library](https://sketchfab.com/feed).
* Alternatively, create a 3D model from scratch if you know how.
3. Import the model into Blender.
4. Apply the Decimate Modifier to reduce the number of vertices (should be less than 10K).
5. Adjust texture size: The maximum recommended texture size is 2048x2048px (use Photoshop for this).
6. Export your model in gLTF format (.glb/.gltf).
* Don't forget to activate the “Compression” checkbox.
7. Check the model using one of the gLTF viewer apps:
- [glTF Report](https://gltf.report/)
- [glTF Viewer from React Three Fiber](https://gltf.pmnd.rs/)
- [Simple glTF Viewer](https://gltf-viewer.donmccurdy.com/)
8. Integrate the model into the "modelComp" folder.

## Write Your Story

* Use JSON format to divide the story into slides. Each slide will be inserted inside a container with a size of 100% of the browser window.
* Avoid long descriptions on a single slide to prevent content overlapping. Try to come up with a title for each section.

## How to Activate Edit Mode
1. Open the main.jsx file and change the boolean value of editMode to true.
```bash
const editMode = true;
```

## Animate the Story
* Theatre JS is a handy framework for creating animations based on a JSON file. For more information, visit [Theatre JS Documentation](https://www.theatrejs.com/docs/latest/getting-started/with-react-three-fiber).

