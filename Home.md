Welcome to the test wiki!

Можно тут предложить документацию вести

Вот можно ссылки вставлять:
[Link #1](https://github.com/vchernobai/test/wiki/Link1)

***

```vex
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

[a](https://github.com/vchernobai/test/wiki/AAA)

`vector vec1, vec2; 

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
} `