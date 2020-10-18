# 1. 
---
print(6);
print(1, 2);
---
6
1 2

## 2. 
---
print(6, "hi");
print("hello", 2, "bye");
---
6 hi
hello 2 bye

### 3.
---
x = 7;
print(x);
print("lucky", x);
print("x is", x);
---
7
lucky 7
x is 7

#### 4.
---

        - x -
      0 1 2 3 4
      0 
-y-   1
      2
      3
      4

pixel at x y (1, 0)
x=0, y=0 is the upper left -- aka (0, 0) the top left pixel of the whole image
x=1, y=0 is the pixel 1 to the right -- aka (1, 0)

##### 5.
Color	    Red number	Green number	Blue number
red	    255	        0	        0
purple	    255	        0	        255
dark yellow 100	        100	        0
white	    255	        255	        255
black	    0	        0	        0