### Выделение точек с порогом по углу (Point Wrangler)

```c++
vector vec1, vec2, vec;
int pt1 = neighbour(0, @ptnum, 0);
int pt2 = neighbour(0, @ptnum, 1);
vec1 = normalize(@P - point(0, "P", pt1));
vec2 = normalize(@P - point(0, "P", pt2));

float degree = degrees(acos(dot(vec1, vec2)));
float degree_threshold = chf("degree_threshold");

if (degree > 180-degree_threshold) {
    i@__low_angle = 1;
}
```

***

### Создание U координаты на кривой (Detail Wrangler)

```c++

int npts[] = primpoints(0, 0);
float sum = 0;
float values[];
foreach(int npt; npts) 
{
    if (npt != 0) 
    {
        vector p_p = point(0, "P" , npt) - point(0, "P" , npt-1);
        float length = length(p_p);
        sum += length;
        append(values, sum);
    }
}

int unit = chi("unit");
float value;
foreach(int npt; npts) 
{
    if (npt != 0) 
    {
    if( unit ) 
    {
        value = values[npt-1]/values[-1];
    } else {
        value = values[npt-1];
    }
    setpointattrib(0, "__curveu", npt, value, "set");  
    }
}

```

***

### Создание атрибута name из групп (Primitive Wrangler)

```c++

string groups[]  = detailintrinsic(0, 'primitivegroups');
int prims[];

foreach( string grp; groups )
{
    int success = inprimgroup(0, grp, @primnum);
    if( success ) s@name = grp;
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

***

### Подгрузка скрипта из внешнего файла (Python)

```python 
import sys
sys.path.insert(0, 'path_to_folder')

import tool
reload(tool)
tool.function()
```

***

### Pre-/Post-Render Script (Python)

>Исполнение скрипта до или после рендера

```python
execfile(hou.getenv('HIP') + '/prerender_script.py')
```

***

### Создание и изменение переменной (Python)

```python
hou.hscript('setenv HIP = hip_path')
```

***

### Удаление под камеру (Point Wrangle)

```c++
string cam = chs("cam_path");
vector ndc = toNDC(cam, @P);
float ov = `ch("overscan")`;

if( ndc[0]+ov < 0 || ndc[0]-ov > 1 || ndc[1]+ov < 0 || ndc[1]-ov > 1 || ndc[2] > 0)
{
    removepoint(0, @ptnum);
}
```

***

### Перезагрузка всей геометрии в сцене  (Python)

```python

import hou
def main():
    allNodes = hou.node('/obj/').allSubChildren()      
    for node in allNodes:
        reload = node.parm('reload')            
        if str(reload) != 'None':
            reload.pressButton()
```

***

### Очистка кэша текстур  (Python)

```python
import hou
hou.hscript("glcache -c;")
```

***

### Отмена записи работы скрипта в Undo  (Python)

```python
with hou.undos.disabler():
    
```
