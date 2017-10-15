> Spoilers: There is no design

Currently, the architecture is divided in 3 chunks:
* Main: main thread code, mainly electron stuff
* Common: Common code and libraries, not related to specifics of main thread or renderer thread
* Renderer: Code related to the page and rendering
    * Components: Specific vue components to be displayed

![](https://user-images.githubusercontent.com/5960567/31586490-0b88b6ac-b1d2-11e7-82c6-8da8b64102c2.png)
_Overall architecture of Gaucho 0.3~0.4_