
Удаление точек между гранями с низким порогом угла между ними

```c++
vector vec1, vec2; 

int pt1 = neighbour(0, @ptnum, 0); 
int pt2 = neighbour(0, @ptnum, 1); 

vec1 = normalize(@P - point(0, "P", pt1)); 
vec2 = normalize(@P - point(0, "P", pt2)); 

float dot = dot(vec1, vec2); 

int numneighbours = neighbourcount(0, @ptnum); 

if (numneighbours == 2) { 
    if (dot <= -ch("threshold")) { 
        removepoint(0, @ptnum); 
    } 
} 
```

***

Пример сцены поцедурного роста растения

<img src="https://github.com/vchernobai/test/blob/master/img/examples/basicPlant_pic1.png" width="384">

[Скачать hip-файл](https://github.com/vchernobai/test/blob/master/scenes/basicPlant.hip)
[Скачать hip-файл](D:/basicPlant.hip)

***

