![NRF52840+ESP32 Mini海报图](https://raw.githubusercontent.com/xiaolongba/wireless-tech/master/pics/ESP32%2BNordic%2052840%20Mini.jpg)

> 此Wiki主要是将NRF52840+ESP32 Mini开发板的教程及其对应的源码进行汇总，并以目录的方式更加清晰地呈现给读者观看。

## 教程
### 入门指南
- 环境搭建
  - ESP32
    - [ESP32开发环境搭建(一)](https://github.com/xiaolongba/wireless-tech/wiki/ESP32%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA(%E4%B8%80))
    - [ESP32开发环境搭建(二)](https://github.com/xiaolongba/wireless-tech/wiki/ESP32%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA(%E4%BA%8C))
    - [ESP32开发环境搭建(三)](https://github.com/xiaolongba/wireless-tech/wiki/ESP32%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA(%E4%B8%89))
  - nRF52840
    - [Nordic 52840开发环境搭建(一)](https://github.com/xiaolongba/wireless-tech/wiki/Nordic-52840%E5%BC%80%E5%8F%91%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA(%E4%B8%80))

- [初识Nordic 52840](https://github.com/xiaolongba/wireless-tech/wiki/%E5%88%9D%E8%AF%86Nordic-52840)

### 入门基础篇
- ESP32
  - [如何创建自己的第一个热点](https://github.com/xiaolongba/wireless-tech/wiki/%E5%A6%82%E4%BD%95%E5%88%9B%E5%BB%BA%E8%87%AA%E5%B7%B1%E7%9A%84%E7%AC%AC%E4%B8%80%E4%B8%AA%E7%83%AD%E7%82%B9)
  - [如何实现按键单击_长按_多击](https://github.com/xiaolongba/wireless-tech/wiki/%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0%E6%8C%89%E9%94%AE%E5%8D%95%E5%87%BB_%E9%95%BF%E6%8C%89_%E5%A4%9A%E5%87%BB)
  - [如何实现ESP32的mbedtls获取天气预报](https://github.com/xiaolongba/wireless-tech/wiki/%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0ESP32%E7%9A%84mbedtls%E8%8E%B7%E5%8F%96%E5%A4%A9%E6%B0%94%E9%A2%84%E6%8A%A5)

- nRF52840
  - [Nordic 52840之Hello World](https://github.com/xiaolongba/wireless-tech/wiki/Nordic-52840%E4%B9%8BHello-World)
## 源码
### 入门基础篇
- ESP32
  - [如何创建自己的第一个热点](https://github.com/xiaolongba/wireless-tech/tree/master/%E8%BD%AF%E4%BB%B6/%E7%BA%A2%E6%97%AD%E6%97%A0%E7%BA%BF%E5%BC%80%E5%8F%91%E6%9D%BF%E5%AE%9E%E6%88%98%E6%95%99%E7%A8%8B%E5%AF%B9%E5%BA%94%E6%BA%90%E7%A0%81/ESP32/ESP32%E7%9A%84%E7%AC%AC%E4%B8%80%E8%AF%BE%EF%BC%9A%E5%A6%82%E4%BD%95%E5%88%9B%E5%BB%BA%E8%87%AA%E5%B7%B1%E7%9A%84%E7%AC%AC%E4%B8%80%E4%B8%AA%E7%83%AD%E7%82%B9/app)
  - [如何实现按键单击_长按_多击](https://github.com/xiaolongba/wireless-tech/tree/master/%E8%BD%AF%E4%BB%B6/%E7%BA%A2%E6%97%AD%E6%97%A0%E7%BA%BF%E5%BC%80%E5%8F%91%E6%9D%BF%E5%AE%9E%E6%88%98%E6%95%99%E7%A8%8B%E5%AF%B9%E5%BA%94%E6%BA%90%E7%A0%81/ESP32/ESP32%E7%9A%84%E7%AC%AC%E4%BA%8C%E8%AF%BE%EF%BC%9A%E6%8C%89%E9%94%AE%E5%8D%95%E5%87%BB%E4%BB%A5%E5%8F%8A%E5%A4%9A%E5%87%BB%E7%9A%84%E5%AE%9E%E7%8E%B0/app)
  - [如何实现ESP32的mbedtls获取天气预报](https://github.com/xiaolongba/wireless-tech/tree/master/%E8%BD%AF%E4%BB%B6/%E7%BA%A2%E6%97%AD%E6%97%A0%E7%BA%BF%E5%BC%80%E5%8F%91%E6%9D%BF%E5%AE%9E%E6%88%98%E6%95%99%E7%A8%8B%E5%AF%B9%E5%BA%94%E6%BA%90%E7%A0%81/ESP32/ESP32%E7%9A%84%E7%AC%AC%E4%B8%89%E8%AF%BE%EF%BC%9A%E5%88%A9%E7%94%A8mbedtls%E8%8E%B7%E5%8F%96%E5%A4%A9%E6%B0%94%E9%A2%84%E6%8A%A5/app)
  - [PWM彩灯](https://github.com/xiaolongba/wireless-tech/tree/master/%E8%BD%AF%E4%BB%B6/%E7%BA%A2%E6%97%AD%E6%97%A0%E7%BA%BF%E5%BC%80%E5%8F%91%E6%9D%BF%E5%AE%9E%E6%88%98%E6%95%99%E7%A8%8B%E5%AF%B9%E5%BA%94%E6%BA%90%E7%A0%81/ESP32/%E5%85%A5%E9%97%A8%E5%9F%BA%E7%A1%80%E7%AF%87%EF%BC%9APWM%E5%BD%A9%E7%81%AF)
- nRF52840
  