### Использование Multiparm Block (Hscript)

>Экспрешн для использования внутри foreach'а
```c++
ch(strcat("../Parm", detail(-1, "iteration", 0)+1))
```

***

### Удаление точек между гранями с низким порогом угла между ними (Point Wrangler)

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

### Создание UV координат на кривой (Detail Wrangler)

```c++

int npts[] = primpoints(0, 0);
int numberOfPoints = len(npts);
int i = 0;
vector sum = {0,0,0};

foreach(int npt; npts) {
    if (npt != 0) {
        vector p_p = point(0, "P" , npt) - point(0, "P" , npt-1);
        float length = length(p_p);
        sum += set(length, 0, 0);
        setpointattrib(0, "uv", npt, sum, "set");        
    }
}

```

***

### Назначение пресетов в HDA (Python)

>Edit Operator Type Properties / Scripts

>Event Handler - Python Module 

```python
hou.pwd().hdaModule().foo()
```

```python
def foo():
    # get preset order from presets list
    preset = hou.pwd().globParms('preset', True)

    # if preset equal what we need, set parameters
    if preset[0].eval() == 1:
        hou.pwd().parm('parm1').set(1.0)
        hou.pwd().parm('parm2').set(3.14159)
        
    if preset[0].eval() == 2:
        hou.pwd().parm('parm1').set(2.5)
        hou.pwd().parm('parm3').set(0.5)
```

### Подгрузка скрипта из внешнего файла (Python)

```python 
import sys
sys.path.insert(0, 'path_to_folder')

import tool
reload(tool)
tool.function()
```

### Pre-/Post-Render Script (Python)

>Исполнение скрипта до или после рендера

```python
execfile('path_to_py_file')
```

### Создание и изменение переменной (Python)

```python
hou.hscript('setenv HIP = hip_path')
```
