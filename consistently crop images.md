consistently crop images
========================

from PIL import Image
import matplotlib.pyplot as plt
from pathlib import Path

def pick_box_two_clicks(img_path):
    img = Image.open(img_path).convert("RGB")

    fig, ax = plt.subplots()
    ax.imshow(img)
    ax.set_title("Click TOP-LEFT, then click BOTTOM-RIGHT. Then close window.")

    pts = plt.ginput(2, timeout=0)  # waits for 2 clicks
    plt.close(fig)

    if len(pts) != 2:
        raise RuntimeError("Did not get 2 clicks.")

    (x1, y1), (x2, y2) = pts
    left, right = sorted([int(round(x1)), int(round(x2))])
    upper, lower = sorted([int(round(y1)), int(round(y2))])
    box = (left, upper, right, lower)
    print("Selected crop box:", box)
    return box

def crop_with_box(img_path, out_path, box):
    img = Image.open(img_path).convert("RGB")
    img.crop(box).save(out_path, quality=95)


dir = Path('/media/jorge/Crucial_X9/streamlines/updates/crop')


img1 = dir / "T0_gray.png"
img2 = dir / "T13_gray.png"
out1 = dir / "T0_gray_cropped.png"
out2 = dir /"T13_gray_cropped.png"



box = pick_box_two_clicks(img1)
crop_with_box(img1, out1, box)
crop_with_box(img2, out2, box)
print("Done.")
