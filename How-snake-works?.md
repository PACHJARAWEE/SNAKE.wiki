## หลักการทำงาน
### function sysCall_init()
* เรียกใช้งานกราฟเริ่มต้น
```
    graph=sim.getObject('/Graph')
```
* เรียกใช้โมเดล แล้วกำหนดเริ่มต้นของ joint, body ,bodyS
```
    model=sim.getObject('.')
    modules={}
    for i=1,9,1 do
        local m={}
        if i~=9 then
            m.vJoint=sim.getObject('./vJoint',{index=i-1})
            m.hJoint=sim.getObject('./hJoint',{index=i-1})
        end
        if i==1 then
            m.body=model
        else
            m.body=sim.getObject('./_bodyRespondable',{index=i-2})
        end
        m.bodyS=sim.getObject('./body',{index=i-1})
        modules[i]=m
    end

```
* กำหนดส่วนที่จะไปแสดงบนกราฟ
```
    joint1Vel=sim.addGraphStream(graph,'Output 1','deg/s',0,{1,0,0})
    joint2Vel=sim.addGraphStream(graph,'Output 2','deg/s',0,{0,1,0})
    joint0Vel=sim.addGraphStream(graph,'Output 0','deg/s',0,{1,0,1})
```
