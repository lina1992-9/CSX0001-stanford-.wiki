1. **PRINT**  

print(6);  
print(1, 2);

6  
1 2

***

2. **STRINGS**  

print(6, "hi");  
print("hello", 2, "bye");  

6 hi  
hello 2 bye

***

3. **VARIABLES**  

x = 7;  
print(x);  
print("lucky", x);  
print("x is", x);  

7  
lucky 7  
x is 7  
***


4. **PIXELS**  

pixel at x y (1, 0)  
x=0, y=0 is the upper left -- aka (0, 0) the top left pixel of the whole image
x=1, y=0 is the pixel 1 to the right -- aka (1, 0)
***


5. **RGB**  

red = 255 (Red) + 0 (Green) + 0 (Blue)  
purple = 255 + 0 + 255  
dark yellow = 100  
white = 255 + 255 + 255  
black = 0 + 0 + 0
***

6. **IMAGE**  

image = new SimpleImage("x.png"); -- load into variable  
image.setZoom(20); -- set zoom option to 20 (10, 20, 30, ... whatever)  
print(image); -- print image to the right, as usual  

pixel = image.getPixel(0, 0); -- upper left pixel  
pixel.setRed(255); -- set red value of that pixel  

***

7. **FOR-LOOP**  

image = new SimpleImage("flowers.jpg");  

for (pixel: image) {  
  pixel.setRed(0);  
  pixel.setGreen(0);  
  pixel.setBlue(0);  
}  

print(image);  

***

8. **IMAGE EXPRESSIONS**  

// your code here  
  pixel.setGreen(pixel.getGreen() * 0.75);  

// your code here  
pixel.setRed(pixel.getRed() * 0.75);  
  pixel.setGreen(pixel.getGreen() * 0.75);  
  pixel.setBlue(pixel.getBlue() * 0.75);  
  // The effect is to make the image darker (towards 0)  

***

9. **GRAYSCALE**  

image = new SimpleImage("liberty-red.jpg");  
for (pixel: image) {  
  pixel.setGreen(pixel.getRed());  
  pixel.setBlue(pixel.getRed() );  
  
}  
print(image);  

Average combines red/green/blue into one number  
The average measures how bright the pixel is 0..255  
Ignoring hue  

image = new SimpleImage("flowers.jpg");  
for (pixel: image) {  
 avg = (pixel.getRed() + pixel.getGreen() + pixel.getBlue()) /3  
 pixel.setRed(avg);  
 pixel.setGreen(avg);  
 pixel.setBlue(avg);  

  
}  
print(image);  

***
