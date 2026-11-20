# Blender Cloud Renderer for Google Colab

Render Blender scenes on a Google Colab GPU using your own Google Drive.

- Supports Eevee and Cycles.
- Renders still images or animation frames.
- Supports Blender 3.6, 4.0-4.5, and 5.0-5.2.
- Uses the Google account authorized by each user.

## Start Here

### [Launch Blender Cloud Renderer in Google Colab](https://colab.research.google.com/github/JonesthemBones/Google-Colab-Blender-Renderer/blob/main/notebooks/Blender_Cloud_Renderer.ipynb)

> **Warning:** The link loads the latest notebook pushed to GitHub. An already-open
> Colab session or a copy saved to Google Drive will not update automatically.
> Reload the link to get the latest version.

- Set the runtime to **GPU**.
- Run the notebook from top to bottom.
- Authorize your own Google Drive when prompted.
- Leave the workspace path as `/content/drive/MyDrive/BlenderCloudRenderer`, or replace it with another folder path inside your `MyDrive`.
- Upload your `.blend` file to `MyDrive/BlenderCloudRenderer/Input/` (or the Input folder name you set in the notebook).
- Set the Input and Output folder names, file name, Blender version, render engine, render mode, resolution, samples, frame range, GPU use, and file format inside the notebook.
- To use a Blender version not listed, enter both its version number and direct Linux x64 `.tar.xz` URL in the custom fields.
- Find results directly in `MyDrive/BlenderCloudRenderer/Output/` (or your configured Output folder).

On first use, the notebook creates this folder in your Drive:

```text
BlenderCloudRenderer/
- config.json
- Input/
- Output/
```

The notebook does not use the publisher's Drive.

## Configuration

The default file is `config.json`. Common settings are:

- `drive.blend_filename`: your `.blend` filename inside the configured input folder. Default: `scene.blend`.
- `drive.input_folder_name`: folder containing the `.blend` file. Default: `Input`.
- `drive.output_folder_name`: folder where rendered files are saved directly. Default: `Output`.
- `render.engine`: `cycles` or `eevee`. Eevee automatically uses the engine supported by the selected Blender version.
- `render.mode`: `still` or `animation`.
- `render.samples`: render samples.
- `blender.major_minor`: Blender version, such as `4.5` or `5.2`.

For animation, set `frame_start`, `frame_end`, and `frame_step`. Frames are saved
as numbered PNG files. Repeated still renders use names such as `render.png`,
`render_001.png`, and `render_002.png`. Animation frames are saved directly in
the Output folder; repeated runs use names such as `animation_001_frame_00001.png`.

## Local development

Requires Python 3. To regenerate the notebook after changing the source cells:

```text
python build_notebook.py
```

The generated notebook is `notebooks/Blender_Cloud_Renderer.ipynb`.

For local rendering, install Blender and add its executable to PATH. Then run:

```text
python run_local.py
```

Blender version downloads are defined in `cells/cell_02_blender.py`.

## License

This project is licensed under the MIT License.
See [LICENSE](LICENSE) for details.
