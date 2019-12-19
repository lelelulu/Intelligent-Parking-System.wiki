Welcome to the Intelligent-Parking-System wiki!


# 1.引言
## 1.1.项目介绍
开发一个简单的基于QT的智能停车场模拟系统.

[Screenshot](https://sm.ms/image/oJvapGndWX4k7Iz)

## 1.2.项目背景
通常，有人值守操作的停车场出口称为半自动停车场管理系统。若无人值守，则称为停车场自动管理系统。停车场管理系统本质上是一个分布式的集散控制系统，由硬件和软件两部分组成。而我们已经学习过这个系统相关知识，比如它的功能，组成以及主要设备，希望在学习完理论课的基础上开发一个简单的基于QT的智能停车场模拟系统

## 1.3.参考资料
《QT Creator快速入门教程》
《24小时QT编程》

# 2.项目开发
## 2.1.项目的需求分析
### 2.1.1.停车场界面设计及实现
（1）系统时间显示

（2）每辆小车进入停车场后的计时时间

（3）小车入口显示屏，小车出口显示屏

（4）控制出入的按钮（入口三个、出口三个）

### 2.1.2.每台小车自身运行控制：
（1）点击按钮in，小车开始移动，当小车车头到达舵机，开启舵机，同时显示小车相关信息（如小车剩余的钱数，进停车场时间等），记录运行时间并显示在lcd屏上；

（2）车身过舵机，舵机杆关闭，小车继续前行，到达指定停车位；

（3）点击按钮out，小车开始离开停车位，当小车车头到达出口舵机，小车运行时间纪录停止，显示小车相关信息（如小车扣除的钱数，出停车场时间等）；

（4）车身过舵机，舵机杆关闭，小车继续前行，到达指定起始地点，并且能够继续重复以上步骤，实现小车再次进入。

### 2.1.3.最终实现三辆车同时进入，计时扣费及显示屏显示互不影响
## 2.2.项目的基本思路
（1）分别为三辆车进行路径规划（即定义三种不同被调用的函数），并为他们分配三个不同的定时器以实现各自的计时。

（2）对于闸机开启与关闭，可专门为闸机定义一个标志位，每辆小车通过各自的需求将标志位置为false或true，从而达到开启或关闭闸机的目的。

（3）开启舵机时，同时执行显示屏函数，显示相关信息即可
## 2.3.项目的界面设计
（1）界面左上方系统时间显示

（2）界面左下方显示每辆小车进入停车场后的计时时间

（3）界面左侧显示小车入口显示屏，右侧显示小车出口显示屏

（4）两侧显示屏的上面为控制出入的按钮，一共6个

## 2.4.项目的开发平台介绍 
本次软件项目开发平台选择的是Qt，Qt是诺基亚开发的一个跨平台的C++图形用户界面应用程序框架。Qt是完全面向对象的，很容易扩展，并且允许真正地组件编程。自从1996年早些时候，Qt进入商业领域，它已经成为全世界范围内数千种成功的应用程序的基础。Qt也是流行的Linux桌面环境KDE 的基础。 基本上，Qt 同 X Window 上的 Motif，Openwin，GTK 等图形界 面库和 Windows 平台上的 MFC，OWL，VCL，ATL 是同类型的东西，但Qt具有优良的跨平台特性、面向对象 、丰富的API、大量的开发文档等优点。
## 2.5.项目的代码功能模块分析
### [2.5.1定义类part1](https://i.loli.net/2019/12/19/pFvmEO18qGLsABP.jpg)
### [2.5.1定义类part2](https://i.loli.net/2019/12/19/l8jY1HfgZncwDER.jpg)
### [2.5.2构造函数&2.5.3普通函数](https://i.loli.net/2019/12/19/egLfaJsGHq2DPpM)
## 2.6.项目的重要代码分析
 
     void MyWidget::carmovetoa1()//小车的移动
     {
     int i=0;
     flag_in=true;//闸机抬起
     this->repaint();//重画函数，将抬起图画载入，刷新画面
     displayup();//入口显示屏显示小车相关信息
     timer1->start();//开始计时小车的运行时间
     delay(1000);//小车等抬杆的延时时间
     for( i=car1->x();i>430;i--)//小车车身过闸机
       {
           car1->setGeometry(i,car1->y(),car1->width(),car1->height());
           delay(3);//防止小车速度过快 
        }
     delay(300);
     flag_in=false;//关闭闸机
     this->repaint();//重画函数，将闸机关闭图画载入，刷新画面
     for(i=car1->x();i>155;i--)//车继续移动
       { car1->setGeometry(i,car1->y(),car1->width(),car1->height());
         delay(3);
       }
    car1->setGeometry(car1->x(),car1->y(),car1->height(),car1->width());
    for(i=car1->y();i<160;i++)//向下移动
       {
        car1->setGeometry(car1->x(),i,car1->width(),car1->height());
        delay(3); 
       }
    car1->setGeometry(car1->x(),car1->y(),car1->height(),car1->width());
    for(i=car1->x();i<300;i++)//向右移动
       { car1->setGeometry(i,car1->y(),car1->width(),car1->height());
         delay(6); 
       }
    }
    Car c1(1,100);
    void MyWidget::displaytime()
       {  count++;//定时器计满一次则加一
          lruntime1->display(count);//显示在对应小车的运行时间记录屏上
        }
    void MyWidget::outa1()
    { //outa1
      int i=0;
      for(i=car1->x();i>155;i--)//小车出停车位,向出口闸机走去
        { 
          car1->setGeometry(i,car1->y(),car1->width(),car1->height());
          delay(6);
        }
      car1->setGeometry(car1->x(),car1->y(),car1->height(),car1->width());
      for(i=car1->y();i<540;i++)
        {
          car1->setGeometry(car1->x(),i,car1->width(),car1->height());
          delay(3); 
        }
     car1->setGeometry(car1->x(),car1->y(),car1->height(),car1->width());
     for(i=car1->x();i<430;i++)//车头到闸机
        {
          car1->setGeometry(i,car1->y(),car1->width(),car1->height());
          delay(3);
        }
     timer1->stop();//计时器停止计时
     delay(300);
     flag_out=true;//闸机杆抬起
     this->repaint();
     displaydown();//显示小车信息
     back();//小车从出口闸机开始向外走，最终回到入口
     }

    //下为函数的定义
    void MyWidget::back() //a1出停车场
    {   int i=0;
        delay(1000);

    for(i=car1->x();i<510;i++)
     { 
      car1->setGeometry(i,car1->y(),car1->width(),car1->height());
      delay(3); 
     }
     delay(300);
     flag_out=false;
     this->repaint();
     for(i=car1->x();i<800;i++)
      {
       car1->setGeometry(i,car1->y(),car1->width(),car1->height());
       delay(1);
       }
    car1->setGeometry(car1->x(),car1->y(),car1->height(),car1->width());
    for(i=car1->y();i>30;i--)
      { 
        car1->setGeometry(car1->x(),i,car1->width(),car1->height());
        delay(1);
      }
    car1->setGeometry(car1->x(),car1->y(),car1->height(),car1->width());
    for(i=car1->x();i>510;i--)
      {
         car1->setGeometry(i,car1->y(),car1->width(),car1->height());
         delay(1);
      }
    }

    void MyWidget::displayup()//入口显示屏
    {  //Car c1(1,100);
        QTime time1 = QTime::currentTime();//获取系统现在的时间
        QString strTime1 = time1.toString("hh:mm:ss");
       //设置系统时间显示格式
        lintime->display(strTime1);//在lcd上显示进入时间
        lremainedmoney->display(c1.Get_Symoney());//c1车的剩余钱数
        lcarid1->display(c1.Get_CarId());//小车的id号
    }

    void MyWidget::displaydown()//出口显示屏
     {   
        QTime time1 = QTime::currentTime();//获取系统现在的时间
        QString strTime1 = time1.toString("hh:mm:ss");//设置系统时间显示格式
        louttime->display(strTime1);//在lcdNumber上显示进入时间
        lremovedmoney->display(count*0.5);//校车扣除钱数
        c1.removemoney(count);//将小车剩余钱数根据停车时间减少
        lremainedmoney2->display(c1.Get_Symoney());//c1车的剩余钱数
        lcarid2->display(c1.Get_CarId());//id号
        count=0;//小车出闸机，将运行时间置为0
        lruntime1->display(count);
      }

# [3.成果展示]()


