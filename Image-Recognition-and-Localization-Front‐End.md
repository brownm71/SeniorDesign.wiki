<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Image Recognition &amp; Localization</h1>
<p>This page documents the image recognition and real-world localization subsystem, which serves as the primary data ingestion layer for the spatial-temporal aggregation library. It is responsible for detecting a reference marker in video frames, tracking objects frame-by-frame, and converting pixel coordinates into real-world positions that are fed into the STI pipeline.</p>
<hr>
<h2>Overview</h2>
<p>The pipeline consists of three stages:</p>
<ol>
<li><strong>Reference Marker Detection</strong> — An AprilTag fixed at a known real-world location is detected in each frame to establish a coordinate reference.</li>
<li><strong>Object Tracking</strong> — A <code>TrackingSystem</code> processes each frame to identify and track objects, producing pixel-space positions over time.</li>
<li><strong>Coordinate Transformation</strong> — A homography matrix derived from the AprilTag maps pixel coordinates to real-world coordinates (in centimeters), which are then suitable for ingestion by the spatial-temporal library.</li>
</ol>
<hr>
<h2>Files</h2>

File | Purpose
-- | --
generateApril.py | Generates the AprilTag marker image used as the physical reference point
findApril.py | Detects and locates the AprilTag in a given image frame
Detection_and_Tracking.py | Runs per-frame object detection and maintains a timeline of pixel positions
testhomographyApril.py | Orchestrates the full pipeline: marker detection → homography → object tracking → real-world coordinate output


<hr>
<h2>Reference Marker: AprilTag</h2>
<p>The system uses an <strong>AprilTag</strong> (family: <code>DICT_APRILTAG_36H11</code>, ID: 42) as a fixed physical reference marker. This family was chosen for its robustness and wide use in localization applications.</p>
<h3>Generating the Marker (<code>generateApril.py</code>)</h3>
<p>Before deployment, a marker image must be generated and physically printed and placed in the environment.</p>
<pre><code class="language-python">import cv2

dictionary = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_APRILTAG_36H11)

marker_id = 42
marker_size = 3840  # pixels — print at high resolution for accuracy
marker_image = cv2.aruco.generateImageMarker(dictionary, marker_id, marker_size)

cv2.imwrite("apriltag_42.png", marker_image)
</code></pre>
<p>The output <code>apriltag_42.png</code> should be printed and placed flat within the camera's field of view. Its physical side length must be measured accurately (the current setup uses <strong>16.5 cm</strong>) and recorded, as this is used to scale the homography.</p>
<hr>
<h2>AprilTag Detection (<code>findApril.py</code>)</h2>
<p>The <code>detect_high_accuracy_marker_zero_april(image)</code> function accepts an image path, detects the AprilTag (ID 42), and returns the <strong>sub-pixel refined corner coordinates</strong>.</p>
<h3>Key Details</h3>
<p><strong>Sub-pixel refinement</strong> is enabled to maximize geometric accuracy:</p>
<pre><code class="language-python">parameters.cornerRefinementMethod = cv2.aruco.CORNER_REFINE_SUBPIX
parameters.cornerRefinementWinSize = 5
</code></pre>
<p>This is critical for homography quality — rough pixel-level corners introduce significant real-world coordinate error, especially when the marker is small in the frame.</p>
<h3>Return Value</h3>
<p>Returns a NumPy array of shape <code>(4, 2)</code> containing the <code>(x, y)</code> pixel coordinates of the marker's four corners, in the order: <strong>Top-Left, Top-Right, Bottom-Right, Bottom-Left</strong>. Returns <code>None</code> if the marker is not found in the frame.</p>
<h3>Usage</h3>
<pre><code class="language-python">from findApril import detect_high_accuracy_marker_zero_april

corners = detect_high_accuracy_marker_zero_april("path/to/frame.png")
if corners is not None:
    print("Marker corners (px):", corners)
</code></pre>
<hr>
<h2>Homography &amp; Coordinate Transformation (<code>testhomographyApril.py</code>)</h2>
<p>Once the marker corners are known in pixel space, a <strong>homography matrix</strong> is computed that maps any pixel coordinate in the frame to a real-world 2D coordinate in centimeters.</p>
<h3>Computing the Homography</h3>
<pre><code class="language-python">def calculate_homography(marker_pixel_corners, marker_size_cm):
    world_corners = np.array([
        [0, 0],
        [marker_size_cm, 0],
        [marker_size_cm, marker_size_cm],
        [0, marker_size_cm]
    ], dtype=np.float32)

    H, _ = cv2.findHomography(pixel_corners, world_corners, cv2.RANSAC)
    return H
</code></pre>
<p>The four world corners define the marker as a square with its top-left at the origin <code>(0, 0)</code> and its bottom-right at <code>(marker_size_cm, marker_size_cm)</code>. RANSAC is used for robustness against minor detection noise.</p>
<blockquote>
<p><strong>Note:</strong> The homography is recomputed each frame when the marker is successfully detected, allowing the system to handle slight camera movement between frames. If detection fails for a frame, the most recently computed homography is reused.</p>
</blockquote>
<h3>Transforming a Point</h3>
<pre><code class="language-python">def get_2d_localization_homography(object_pixel, H) -&gt; tuple[float, float]:
    obj_pt_array = np.array([[object_pixel]], dtype=np.float32)
    world_pt_array = cv2.perspectiveTransform(obj_pt_array, H)
    return (float(world_pt_array[0, 0, 0]), float(world_pt_array[0, 0, 1]))
</code></pre>
<p>Pass any <code>(x, y)</code> pixel coordinate and the homography matrix <code>H</code> to receive its real-world <code>(X_cm, Y_cm)</code> position.</p>
<hr>
<h2>Object Tracking (<code>Detection_and_Tracking.py</code> / <code>TrackingSystem</code>)</h2>
<p>The <code>TrackingSystem</code> class processes individual frames and maintains a <code>timeline</code> — a dictionary indexed by frame number, where each entry maps object IDs to their detected pixel positions.</p>
<pre><code class="language-python">system = TrackingSystem()
frame = system.process_frame("frames/frame_0042.png", frame_index)
</code></pre>
<p>After processing all frames, <code>system.timeline</code> contains:</p>
<pre><code class="language-python">{
    0: { "object_id_1": { "bottom_middle": (x, y), ... }, ... },
    1: { ... },
    ...
}
</code></pre>
<p>The <code>"bottom_middle"</code> point is used as the object's ground contact point for localization, which reduces perspective-induced positional error compared to using the bounding box center.</p>
<hr>
<h2>Full Pipeline (<code>testhomographyApril.py</code>)</h2>
<p>The orchestration script ties all components together:</p>
<pre><code class="language-python">system = TrackingSystem()
frames = sorted(os.listdir("frames"))

f = 0
for frame_path in frames:
    # 1. Detect reference marker
    corners = detect_high_accuracy_marker_zero_april("frames/" + frame_path)
    if corners is not None:
        markerLocationArray = corners

    # 2. Compute homography
    H = calculate_homography(markerLocationArray, 0.165)  # 16.5 cm marker

    # 3. Run object detection &amp; tracking
    system.process_frame("frames/" + frame_path, f)
    f += 1

# 4. Convert all tracked pixel positions to real-world coordinates
for t in range(len(frames)):
    for obj_id in objectPixelDict[t].keys():
        pixel_point = objectPixelDict[t][obj_id]["bottom_middle"]
        world_coords = get_2d_localization_homography(pixel_point, H)
        print(f"{obj_id}: {world_coords}")
</code></pre>
<h3>Output</h3>
<p>For each timestep and each tracked object, a real-world <code>(X_cm, Y_cm)</code> coordinate is produced. These coordinates are the intended input to the spatial-temporal aggreg</p></body></html><!--EndFragment-->
</body>
</html>