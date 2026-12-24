# 3D maps from two cameras

A car with two cameras side by side can work out how far away things are, the way our eyes do. This project turns such a drive into a 3D map of the street, using NumPy.

1. **Match:** find each point of the left picture in the right one. The further it shifts, the closer it is.
2. **Check:** match again from right to left, and drop the points that disagree.
3. **Build:** turn the matches into 3D points and join every frame into one map.

## Results

| Drive | Length | Points in the map | Time to build |
|---|---|---|---|
| Virtual KITTI 2 (computer-made) | 97 m | 389,491 | 27 s |
| KITTI (real street) | 140 m | 438,908 | 35 s |

The simple way to match compares brightness, and it breaks when one camera is darker than the other. We also tried ZNCC, which ignores overall brightness:

| Right picture | Average error, simple | Average error, ZNCC |
|---|---|---|
| Normal | 1.51 pixels | **1.11** |
| Darkened | 23.09 pixels | **1.11** |

[The report](Assignment3_Report.pdf) has the pictures and the rest of the numbers.

## Run it

The driving clips come from the course and are in `Assignment3.zip`. Copy only its `data` folder into `Assignment3`, because the rest is the blank starter code and would overwrite ours. Then:

```bash
cd Assignment3
pip install -r code/requirements.txt
python code/run.py experiments
python code/run.py map --sequence kitti --window auto
```

Without the clips, you can still run `python code/check.py all`, which tests each part on small examples.

## Made by

Adham Anas and Badr Elsayed, for a computer vision course at Alexandria University. The course staff wrote the starter code, including everything in `code/_provided`.
