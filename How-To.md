This needs to be added to your project to integrate box2dlights

in ApplicationListener#create:
```java
    rayHandler = new RayHandler(world);
```
You can disable shadows with:
```java
    rayHandler.setShadows(false);
```
You can set the ambient light with
```java
    rayHandler.setAmbientLight(R, G, B, Alfa);
    rayHandler.setBlurNum(3);
```
This will create a new white-point light. RAY_NUM is the number of ray lights (e.g.: 4 is a simple star).
```java
    new PointLight(rayHandler, RAYS_NUM, new Color(1,1,1,1), lightDistance, x, y);
```
In your render() loop, after you have drawn everything you want to light:
```java
    rayHandler.setCombinedMatrix(camera);
    rayHandler.updateAndRender();
```
Remember to dispose():
```java
    rayHandler.dispose();
```
Examples of Box2d lighting
* Sample code and showcase available at [libGDX.info](https://web.archive.org/web/20211024055657/https://libgdx.info/box2d-light-pooled-particle-effects-and-particleemitter2d/)
* For more details, see this [example](https://github.com/libgdx/box2dlights/blob/master/test/tests/Box2dLightTest.java).