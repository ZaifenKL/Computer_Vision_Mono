# Computer Vision — Zaifen King Loeza

Classical computer vision projects in Python (OpenCV, NumPy), built as part of my Master's in Applied Artificial Intelligence at Tec de Monterrey. Each project is self-contained: notebook, input images, outputs, and a short README with the results up front.

## Projects

| Project | What it shows | Key techniques | Headline result |
|---|---|---|---|
| [Keypoint Detection & Panorama Generation](keypoint_detection_and_panorama_generation/) | Stitching a Mount Dana panorama from overlapping photos | Harris corners, ORB/SIFT descriptors, feature matching, RANSAC homography | Panorama assembled from matched keypoints across overlapping views |
| [Visual Recognition for Street View](visual_recognition_for_street_view/) | Recognizing the Palacio Postal in Mexico City across two Google Street View viewpoints | Harris threshold comparison, ORB and SIFT, BFMatcher kNN matching, Lowe ratio test, RANSAC homography | SIFT: 423 matches, 236 inliers (55.8%) vs. ORB: 37 matches, 7 inliers (18.92%) on a repetitive façade |

## What these projects demonstrate

- Corner and keypoint detection (Harris, ORB, SIFT) and descriptor matching
- Geometric verification with RANSAC and homography estimation
- Comparing methods with concrete metrics — matches and inliers — instead of visual impression alone
- Honest analysis of failure modes, e.g. repetitive windows confusing binary descriptors

## Tools

Python · OpenCV · NumPy · Jupyter (Google Colab)
