OpenFoam STL Making Script
========================

# --- Set directory here ---

import cv2
import os
import numpy as np
import svgwrite
import matplotlib.pyplot as plt
#
# --- Parameters ---

# --- Set directory here ---
base_dir = r'C:\Users\jorge\Box\Morales_Lab\Biofilm_Collab\Bio_Film_STLs\Training_Image_2_SVG'
img_path = os.path.join(base_dir, 'brightfield_frame_045_Ref_biofilm.tif')
svg_output = os.path.join(base_dir, 'biofilm.svg')

pad = 10  # padding in pixels
close_kernel_size = (4, 4)  # for joining nearby shapes


invert_image = False  # Toggle this if you are getting a boarder around the image of the surface


binary = cv2.imread(img_path, cv2.IMREAD_GRAYSCALE)
if binary is None:
    raise FileNotFoundError(f"Failed to load image at: {img_path}")

if invert_image:
    binary = cv2.bitwise_not(binary)


# --- Step 2: Pad image to preserve edge blobs ---
binary_padded = cv2.copyMakeBorder(binary, pad, pad, pad, pad, cv2.BORDER_CONSTANT, value=0)

# --- Step 3: Morphological closing to fuse nearby shapes ---
#kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, close_kernel_size)
#closed = cv2.morphologyEx(binary_padded, cv2.MORPH_CLOSE, kernel)

# --- Step 4: Detect contours with hierarchy (to get nested holes) ---
#contours, hierarchy = cv2.findContours(closed, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE) # change this to cv2.RETR_TREE from cv2.RETR_CCOMP
contours, hierarchy = cv2.findContours(binary_padded, cv2.RETR_TREE, cv2.CHAIN_APPROX_SIMPLE) # change this to cv2.RETR_TREE from cv2.RETR_CCOMP
hierarchy = hierarchy[0]

# --- Step 5: Subtract padding and classify outer/inner ---
outer_contours = []
inner_contours = []

for idx, hier in enumerate(hierarchy):
    cnt = contours[idx].copy()
    cnt[:, 0, 0] -= pad  # x shift
    cnt[:, 0, 1] -= pad  # y shift

    # if cv2.contourArea(cnt) < 5:
    #     continue  # skip tiny specks

    if cv2.contourArea(cnt) < 10 or len(cnt) < 3:
        continue

    if hier[3] == -1:
        outer_contours.append(cnt)
    else:
        inner_contours.append(cnt)

# --- Step 6: Estimate SVG size ---
all_pts = np.vstack(outer_contours + inner_contours)
w = int(all_pts[:, 0, 0].max() + 10)
h = int(all_pts[:, 0, 1].max() + 10)

# --- Step 7: Export SVG with nested paths ---
dwg = svgwrite.Drawing(svg_output, size=(f"{w}px", f"{h}px"))

# def contour_to_path(cnt):
#     return "M " + " L ".join(f"{pt[0][0]},{pt[0][1]}" for pt in cnt) + " Z"

def contour_to_path(cnt):
    if not np.allclose(cnt[0][0], cnt[-1][0], atol=1e-2):
        cnt = np.vstack([cnt, [cnt[0]]])
    return "M " + " L ".join(f"{pt[0][0]},{pt[0][1]}" for pt in cnt) + " Z"

for cnt in outer_contours:
    dwg.add(dwg.path(d=contour_to_path(cnt), fill='none', stroke='black', stroke_width=0.5))

for cnt in inner_contours:
    dwg.add(dwg.path(d=contour_to_path(cnt), fill='none', stroke='red', stroke_width=0.5))

dwg.save()
print(f"✅ SVG saved to: {svg_output}")

# --- Step 8: Optional Preview ---
preview = cv2.cvtColor(binary, cv2.COLOR_GRAY2BGR)
cv2.drawContours(preview, outer_contours, -1, (0, 255, 0), 1)  # Green
cv2.drawContours(preview, inner_contours, -1, (0, 0, 255), 1)  # Red

plt.figure(figsize=(12, 8))
plt.title("Final Contours (Green: Outer, Red: Inner)")
plt.imshow(preview)
plt.axis('off')
plt.show()