+ Initialize Sensey under your onCreate() in the activity/service
```java
Sensey.getInstance().init(context);
```

+ Next to enable detection for
  + Shake
    ```java
    Sensey.getInstance().startShakeDetection(new ShakeDetector.ShakeListener() {
                      @Override
                      public void onShakeDetected() {
                          // Shake detected, do something
                      }
                  });
    ```
    
    If you want to modify the `threshold` , pass an `int` as value
    ```java
    Sensey.getInstance().startShakeDetection(threshold, new ShakeDetector.ShakeListener() {
                      @Override
                      public void onShakeDetected() {
                          // Shake detected, do something
                      }
                  });
    ```

  + Flip
    ```java
    Sensey.getInstance().startFlipDetection(new FlipDetector.FlipListener() {
                        @Override
                        public void onFaceUp() {
                            // Face up detected, do something
                        }

                        @Override
                        public void onFaceDown() {
                            // Face down detected, do something
                        }
                    });
    ```
  + Orientation
    ```java
    Sensey.getInstance().startOrientationDetection(new OrientationDetector.OrientationListener() {
                        @Override
                        public void onTopSideUp() {
                            // Top side up detected, do something
                        }

                        @Override
                        public void onBottomSideUp() {
                             // Bottom side up detected, do something
                        }

                        @Override
                        public void onRightSideUp() {
                            // Right side up detected, do something
                        }

                        @Override
                        public void onLeftSideUp() {
                             // Left side up detected, do something
                        }
                    });
    ```
  + Proximity
    ```java
    Sensey.getInstance().startProximityDetection(new ProximityDetector.ProximityListener() {
                        @Override
                        public void onNear() {
                            // Near, do something
                        }

                        @Override
                        public void onFar() {
                            // far, do something
                        }
                    });
    ```

  + Light
    ```java
    Sensey.getInstance().startLightetection(new LightDetector.LightListener() {
            @Override public void onDark() {
              // Dark
            }

            @Override public void onLight() {
              // Light
            }
          });
    ```

    If you want to modify the `threshold` , pass an `int` as value
    ```java
    Sensey.getInstance().startLightetection(threshold,new LightDetector.LightListener() {
            @Override public void onDark() {
              // Dark
            }

            @Override public void onLight() {
              // Light
            }
          });
    ```



+ To disable detection for
    + Shake
    ```java
     Sensey.getInstance().stopShakeDetection();
    ```
    + Flip
    ```java
      Sensey.getInstance().stopFlipDetection();
    ```
    + Orientation
    ```java
     Sensey.getInstance().stopOrientationDetection();
    ```
    + Proximity
    ```java
     Sensey.getInstance().stopProximityDetection();
    ```
    + Light
    ```java
     Sensey.getInstance().stopLightDetection();
    ```