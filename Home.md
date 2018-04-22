Welcome to the test wiki!

Полезные ссылки

[Примеры VEX, Python](https://github.com/vchernobai/test/wiki/%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80%D1%8B-VEX,-Python)


***

```c++
vector vec1, vec2; 

int pt1 = neighbour(0, @ptnum, 0); 
int pt2 = neighbour(0, @ptnum, 1); 

vec1 = normalize(@P - point(0, "P", pt1)); 
vec2 = normalize(@P - point(0, "P", pt2)); 

float dot = dot(vec1, vec2); 

int numneibours = neighbourcount(0, @ptnum); 

if (numneibours == 2) { 
if (dot <= -ch("threshold")) { 
removepoint(0, @ptnum); 
} 
} 
```

***

Еще ссылка [a](https://github.com/vchernobai/test/wiki/AAA)
