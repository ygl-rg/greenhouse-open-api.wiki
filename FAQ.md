System FAQ
===========

1. General
   1. What is rgy_a7?
      * rgy_a7 is a greenhouse automatics engine, supporting many sensors. It contains numerous functions which are used to manage greenhouse, planting and monitoring. see [System Description](https://github.com/ygl-rg/greenhouse-open-api/wiki/system-description-of-rgyabby-a7) for detail.

   2. Why Should I use?
      * [System Advantage](https://github.com/ygl-rg/greenhouse-open-api/wiki/System-Advantage)

2. Installation
      * Hardware Installation (On Site)
        
        We(roundgis) take care about the on-site installation. On-site installation consists of following steps:
        * survey 
        * design network topology (determine what kind of network will be applied)
        * determine the number of used sensors
        * start installation
        * network configuration 
        * system configuration
        * final testing

        On-site installation usually take a few hours.

      * Software Installation
        
        rgy_a7 is cloud based so there is no need to install anything except a modern web browser. Modern web browser herein stands for Internet Explorer (10.0+), Firefox and Google Chrome. UIs have been carefully tested on Google Chrome. We recommend Google Chrome due to its speed and stability.


3. Usage
      * What will happen if network is broken when switch is on?
        
        There are two cases:
          1. Duration of switch on > 4 minutes. Switch will be off automatically after 4 minutes. 
          2. Duration of switch on <= 4 minutes. Switch will be off when time is up.

        In summary: switches won't be on forever.

      * Is system functional after network offline?

          No, rgy_a7 requires full functional network. If you do really care about it, you may consider deploy our portable rgy_a7 so that you can use it locally.
        
        