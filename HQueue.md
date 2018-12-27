<img src="https://github.com/vchernobai/HoudiniTeam/blob/master/img/hqueue/hqueue_pic001.jpg" width="512">

Рендер ферма использует встроенный в Houdini рендер-менеджер [HQueue](http://www.sidefx.com/docs/houdini/ref/hqueue.html). В ropnet это нода _HQueue Render_, в которую подключается нода мантры. 

Очень важно, чтобы все пути во всей сцены были назначены относительно переменной JOB, иначе машины на ферме их не найдут.


### Настройки _HQueue Render_

<img src="https://github.com/vchernobai/HoudiniTeam/blob/master/img/hqueue/hqueue_pic002.jpg" width="512">

Из важных настроек во вкладке _General_ есть выпадающий список переключения с рендера hip файла на рендер IFD. В списке нужно выбрать _Use Existing IFDs_. Из появившихся новых параметров очень важен _IFD Path_. Это путь к IFD файлам, сгенерированым нами нодой мантры (об этом позже). В параметре _Start/End/Inc_ ставится диапозан кадров, который будет послан для рендера на ферму, и не важно если в мантре все выставлено, в этом случае те настройки не имеют никакого значения.

_Submit Job_ - послать на рендер.

### Настройки _Mantra_

<img src="https://github.com/vchernobai/HoudiniTeam/blob/master/img/hqueue/hqueue_pic003.jpg" width="512">

Перед тем как отправлять рендер на ферму в ноде мантры нужно сгенерить [IFD](http://www.sidefx.com/docs/houdini/render/ifd_workflows.html) файлы.

Это делается во вкладке _Driver_. Нужно включить галочку _Disk File_ и указать путь сохранения IFD. Также нужно использовать экспрешн _$F4_ для создания для каждого кадра, иначе все будет перезаписываться. Выставить нужное значение диапазона кадров и нажать _Render to Disk_. Сам рендер кадра идти не будет, а только создаст IFD файлы. 