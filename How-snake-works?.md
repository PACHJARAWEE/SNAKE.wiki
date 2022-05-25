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
* กำหนดกราฟ เพิ่มส่วนที่จะไปแสดงบนกราฟ
```
    joint1Vel=sim.addGraphStream(graph,'Output 1','deg/s',0,{1,0,0})
    joint2Vel=sim.addGraphStream(graph,'Output 2','deg/s',0,{0,1,0})
    joint0Vel=sim.addGraphStream(graph,'Output 0','deg/s',0,{1,0,1})
```
* กำหนดตัวแปรที่เกี่ยวข้องกับการเคลื่อนที่แล้วกำหนดตำแหน่งเริ่มต้นให้เป็น 0
```
    moduleCount=8
    interModuleDelay=6
    verticalMovementTable={}
    horizontalMovementTable={}
    tableLength=moduleCount*interModuleDelay
    for i=1,tableLength,1 do
        table.insert(verticalMovementTable,0)
        table.insert(horizontalMovementTable,0)
    end
```
* กำหนดตัวแปรที่ใช้เกี่ยวกับการคำนวณ adaptive cpg
```
    s = 0
    c = {0,0,0}
    o = {0,0,0}
    maxHAngle=45
    alpha =1.5
    phi = math.pi/8
    mew = 0.9
    A  = 0.01
    B = 0.001
    w0 = {0.1,0.1,0.001}
    w0_af = w0
```

### function sysCall_sensing()
* รับค่าที่จะไปแสดงบนกราฟ 
```
    sim.setGraphStreamValue(graph,joint1Vel,o[1])
    sim.setGraphStreamValue(graph,joint2Vel,o[2])
    sim.setGraphStreamValue(graph,joint0Vel,o[3])
```

### function sysCall_actuation()
* กำหนดความเร็วในการเคลื่อนที่
```
    angle = sim.getJointVelocity(modules[1].vJoint)
```
* Adaptive CPG
```
    w = {alpha*math.cos(phi), alpha*math.sin(phi), alpha*(-math.sin(phi)), alpha*math.cos(phi)}
    phi = phi+(mew*w0_af[1]*o[2]*w[2]*o[3])
    w0_af[1] = w0_af[1]-A*o[3]*o[1]-B*(w0_af[1]-w0[1])
    w0_af[2] = w0_af[2]-A*o[3]*o[1]-B*(w0_af[2]-w0[2])
    w0_af[3] = w0_af[3]+A*o[3]*angle-B*(w0_af[3]-w0[3])
    c[1] = w[1]*o[1] + w[2]*o[2] + w0_af[1]*o[3]
    c[2] = w[3]*o[1] + w[4]*o[2]
    c[3] = w0_af[2]*o[1] + w0_af[3]*angle
```
* transfer function
```
    o[1] = 1/(1+math.exp(-c[1]))
    o[2] = 1/(1+math.exp(-c[2]))
    o[3] = 1/(1+math.exp(-c[3]))
```
* กำหนดตำแหน่ง joint หน้าสุดของโมเดลงู
```
    s = s+sim.getSimulationTimeStep()
    vPos=maxHAngle*(math.pi/180)*math.sin(s*2.5)*o[1]
    hPos=0

```
* นำค่าตำแหน่งสุดท้ายออก แล้วแทรกค่าตำแหน่งหน้าสุดแทน
```
    table.remove(verticalMovementTable,tableLength)
    table.remove(horizontalMovementTable,tableLength)
    table.insert(verticalMovementTable,1,vPos)
    table.insert(horizontalMovementTable,1,hPos)

```
* ลูปการอัพเดตตำแหน่งของแต่ละ joint
```
    for i=1,#modules-1,1 do
        sim.setJointTargetPosition(modules[i].vJoint,verticalMovementTable[(i-1)*interModuleDelay+1])
        sim.setJointTargetPosition(modules[i].hJoint,horizontalMovementTable[(i-1)*interModuleDelay+1])
        --print("verticalMovementTable is ",verticalMovementTable[(i-1)*interModuleDelay+1])
        --print("horizontalMovementTable is ",horizontalMovementTable[(i-1)*interModuleDelay+1])
    end

```



## พื้นที่จำลองการทำงาน

![image](https://imgur.com/zQZobPB)
![image](https://imgur.com/upH3eaC)