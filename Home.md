##### 1. 测试条件： 直接待机 （main程序无其他代码，直接进入for循环待机）

稳定电流：256~257 uA
代码如下：

```c
int main(void)
{
    for (;;)
    {
        idle_state_handle();			 
    }
}
```

##### 2. 测试条件：初始化sdk,但不启动蓝牙

稳定电流：265.9~257.0 uA

代码如下：

```c
int main(void)
{
    bool erase_bonds;
	 //日志初始匍
    log_init();
	//软件定时噍
    timers_init();

   //电源管理
    power_management_init();

		//SDK使用示例
		rjy_ble_sdk_init_t  sdk_init = {
			//蓝牙状态改变回调
			.rjy_ble_change_handler =rjy_ble_change_handler,
			//运动模式切换回调
			.sport_type_change_handler =rjy_sport_type_change_handler,
			.firmware_upgrade_handler = rjy_firmware_upgrade_handler,
			//时钟回调,每秒1次
			.rjy_clock_handler =NULL,
			
		};
		
  	rjy_ble_sdk_init(&sdk_init);
 
    services_init();

  	rjy_app_timer_init();
	rjy_app_timer_start();


    for (;;)
    {
        idle_state_handle();
			 
    }
		
		
}

```



##### 3.测试条件：初始化sdk和按键,但不启动蓝牙 (按键初始化等)

稳定电流：0.39~0.41 mA

代码如下：

```c
int main(void)
{
    bool erase_bonds;

    // Initialize.
	   //日志初始匍
    log_init();
	//软件定时噍
    timers_init();
   // 按键 led初始匍
    buttons_leds_init(&erase_bonds);
   //电源管理
    power_management_init();

		//SDK使用示例
		rjy_ble_sdk_init_t  sdk_init = {
			//蓝牙状态改变回调
			.rjy_ble_change_handler =rjy_ble_change_handler,
			//运动模式切换回调
			.sport_type_change_handler =rjy_sport_type_change_handler,
			.firmware_upgrade_handler = rjy_firmware_upgrade_handler,
			//时钟回调,每秒1次
			.rjy_clock_handler =NULL,
			
		};
		
  	rjy_ble_sdk_init(&sdk_init);
 
    services_init();

  	rjy_app_timer_init();
	rjy_app_timer_start();



    for (;;)
    {
        idle_state_handle();
			 
    }

}

```





##### 4.测试条件：初始化sdk，并启动蓝牙  （扫描间隔9000ms，窗口：1000ms）

稳定电流：0.4~4.1mA   （待机电流0.4mA左右）

代码如下： 



```c
int main(void)
{
    bool erase_bonds;

    // Initialize.
	   //日志初始匍
    log_init();
	//软件定时噍
    timers_init();
   // 按键 led初始匍
    buttons_leds_init(&erase_bonds);
   //电源管理
    power_management_init();

		//SDK使用示例
		rjy_ble_sdk_init_t  sdk_init = {
			//蓝牙状态改变回调
			.rjy_ble_change_handler =rjy_ble_change_handler,
			//运动模式切换回调
			.sport_type_change_handler =rjy_sport_type_change_handler,
			.firmware_upgrade_handler = rjy_firmware_upgrade_handler,
			//时钟回调,每秒1次
			.rjy_clock_handler =NULL,
			
		};
		
  	rjy_ble_sdk_init(&sdk_init);
 
    services_init();

  	rjy_app_timer_init();
	rjy_app_timer_start();

    rjy_ble_start();

    for (;;)
    {
        idle_state_handle();
			 
    }
		
		
}

```



##### 6.测试条件：初始化sdk （扫描间隔100ms，窗口：100ms）

稳定电流：12.0~12.40mA   （待机电流1mA左右）





##### 5.测试条件：初始化sdk （扫描间隔100ms，窗口：100ms），定时器启停蓝牙 （1：9）

稳定电流：0.97~6.7mA   （待机电流1mA左右）

定时器代码如下： rjy_ble_advertising_timer_handler

```
//启动蓝牙
if((now-ble_scan_stop_time)>=18 && rjy_ble_runtime.ble_control.is_ble_shutdown){
      NRF_LOG_INFO("ble start =%d,now=%d,stop_time=%d ",ble_scan_start_time,now,ble_scan_stop_time)
        scan_start();
        ble_scan_start_time = now;
        rjy_ble_runtime.ble_control.is_ble_shutdown  =false;

}else{
        if((now-ble_scan_start_time)>=2 && !rjy_ble_runtime.ble_control.is_ble_shutdown ){

            NRF_LOG_INFO("ble stop =%d,now=%d,stop_time=%d ",ble_scan_start_time,now,ble_scan_stop_time)
            nrf_ble_scan_stop();
            rjy_ble_runtime.ble_control.is_ble_shutdown  =true;
            ble_scan_stop_time = now;

        }
}
```





//时间 

//按键启动 5分钟  

//晚上10点~操作6 工作

//开机启动工作5分钟

