### Resclae

* **Dowsampling**

```python   
for each pixel p from original image: 
     find nearest pixel p00,p01,p10,p11
     dx = (p.x - p00.x)/xstep; mx = 1 - dx;
     dy = (p.y - p00.x)/xstep; my = 1 - dy;
     p00.val += p.val * mx*my
     p01.val += p.val * dx*my
     p10.val += p.val * mx*dy
     p11.val += p.val * dx*dy 
```

 
