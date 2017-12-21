> The way listeners are passed, registered and unregistered has been changed since version `1.4.0`.

## Setup
### Initialize Sensey,under your `onCreate()` in the activity/service, call
```java
Sensey.getInstance().init(context);
```
If you wish to alter the sampling period of data by Sensey, use the below `init` function 
```java
Sensey.getInstance().init(context,samplingPeriod)
```

where `samplingPeriod` can be anyone from the below options
  + `Sensey.SAMPLING_PERIOD_FASTEST`
  + `Sensey. SAMPLING_PERIOD_GAME`  
  + `Sensey. SAMPLING_PERIOD_NORMAL` // Default
  + `Sensey. SAMPLING_PERIOD_UI`

### To stop Sensey, under your `onDestroy()` in the activity/service, call
```java
 // *** IMPORTANT ***
 // Stop Sensey and release the context held by it
 Sensey.getInstance().stop();
```

## Next to enable detection for

### Shake
+ Create an instance of ShakeListener
```java
ShakeDetector.ShakeListener shakeListener=new ShakeDetector.ShakeListener() {
   @Override public void onShakeDetected() {
       // Shake detected, do something
   }
   
   @Override public void onShakeStopped() {
       // Shake stopped, do something
   }

};
```
+ Now to start listening for Shake gesture, pass the instance `shakeListener` to `startShakeDetection()` function
```java
Sensey.getInstance().startShakeDetection(shakeListener);
```
If you want to modify the `threshold` and `time` before declaring that shake gesture is stopped, use
```java
Sensey.getInstance().startShakeDetection(threshold,timeBeforeDeclaringShakeStopped,shakeListener);
```
+ To stop listening for Shake gesture, pass the instance `shakeListener` to `stopShakeDetection()` function
```java
Sensey.getInstance().stopShakeDetection(shakeListener);
```

### Movement
+ Create an instance of MovementListener
```java
MovementDetector.MovementListener movementListener=new MovementDetector.MovementListener() {
   @Override public void onMovement() {
       // Movement detected, do something
   }
   
   @Override public void onStationary() {
       // Movement stopped, do something
   }

};
```
+ Now to start listening for Movement gesture, pass the instance `movementListener` to `startMovementDetection()` function
```java
Sensey.getInstance().startMovementDetection(movementListener);
```
If you want to modify the `threshold` and `time` before declaring that movement gesture is stopped, use
```java
Sensey.getInstance().startMovementDetection(threshold,timeBeforeDeclaringStationary,movementListener);
```
+ To stop listening for Movement gesture, pass the instance `movementListener` to `stopMovementDetection()` function
```java
Sensey.getInstance().stopMovementDetection(movementListener);
```


### PickupDevice
+ Create an instance of PickupDeviceListener
```java
PickupDeviceDetector.PickupDeviceListener pickupDeviceListener = new PickupDeviceDetector.PickupDeviceListener() {
        @Override
        public void onDevicePickedUp() {
            // Device picked up
        }

        @Override
        public void onDevicePutDown() {
           // Device put down
        }
};
```
+ Now to start listening for PickupDevice gesture, pass the instance `pickupDeviceListener` to `startPickupDeviceDetection()` function
```java
Sensey.getInstance().startPickupDeviceDetection(pickupDeviceListener);
```
+ To stop listening for PickupDevice gesture, pass the instance `pickupDeviceListener` to `stopPickupDeviceDetection()` function
```java
Sensey.getInstance().stopPickupDeviceDetection(pickupDeviceListener);
```


### Scoop
+ Create an instance of ScoopListener
```java
ScoopDetector.ScoopListener scoopListener=new ScoopDetector.ScoopListener() {
        @Override
        public void onScooped() {
            // Scoop gesture detected, do something
        }
};
```
+ Now to start listening for Scoop gesture, pass the instance `scoopListener` to `startScoopDetection()` function
```java
Sensey.getInstance().startScoopDetection(scoopListener);
```
+ To stop listening for Scoop gesture, pass the instance `scoopListener` to `stopScoopDetection()` function
```java
Sensey.getInstance().stopScoopDetection(scoopListener);
```

### Steps
+ Create an instance of ScoopListener
```java
StepListener stepListener= new StepListener() {
        @Override
        public void stepInformation(final int noOfSteps, 
                                    final float distanceInMeter, 
                                    final int stepActivityType) {
        // Steps are detected
        String typeOfActivity;
        switch (stepActivityType) {
            case StepDetectorUtil.ACTIVITY_RUNNING:
                // Running;
                break;
            case StepDetectorUtil.ACTIVITY_WALKING:
                // Walking;
                break;
            default:
                // Not moving, still;
                break;
        }
            
        }
};
```
+ Now to start listening for Steps, pass the instance `stepListener` to `startStepDetection()` function
```java
Sensey.getInstance().startStepDetection(context, stepListener, StepDetectorUtil.MALE);
```
> where `StepDetectorUtil` has 2 possible values `MALE` and `FEMALE` as the third argument.

+ To stop listening for Steps, pass the instance `stepListener` to `stopStepDetection()` function
```java
Sensey.getInstance().stopStepDetection(stepListener);
```


### Chop
+ Create an instance of ChopListener
```java
ChopDetector.ChopListener chopListener=new ChopDetector.ChopListener() {
   @Override public void onChop() {
       // Chop gesture detected, do something
   }
};
```
+ Now to start listening for Chop gesture, pass the instance `chopListener` to `startChopDetection()` function
```java
Sensey.getInstance().startChopDetection(chopListener);
```
If you want to modify the `threshold` and `time` for chop gesture, use
```java
Sensey.getInstance().startChopDetection(threshold,timeForChopGesture,chopListener);
```
+ To stop listening for Chop gesture, pass the instance `chopListener` to `stopChopDetection()` function
```java
Sensey.getInstance().stopChopDetection(chopListener);
```

### WristTwist
+ Create an instance of WristTwistListener
```java
WristTwistDetector.WristTwistListener wristTwistListener=new WristTwistDetector.WristTwistListener() {
   @Override public void onWristTwist() {
       // Wrist Twist gesture detected, do something
   }
};
```
+ Now to start listening for Wrist Twist gesture, pass the instance `wristTwistListener` to `startWristTwistDetection()` function
```java
Sensey.getInstance().startWristTwistDetection(wristTwistListener);
```
If you want to modify the `threshold` and `time` for wrist twist gesture, use
```java
Sensey.getInstance().startWristTwistDetection(threshold,timeForWristTwistGesture,wristTwistListener);
```
+ To stop listening for Wrist Twist gesture, pass the instance `wristTwistListener` to `stopWristTwistDetection()` function
```java
Sensey.getInstance().stopWristTwistDetection(wristTwistListener);
```

### SoundLevel
+ Create an instance of SoundLevelListener
```java
SoundLevelDetector.SoundLevelListener soundLevelListener=new SoundLevelDetector.SoundLevelListener() {
   @Override public void onSoundDetected(float level) {
       //Sound Level in dB is detected, do something
   }
};
```
+ Now to start listening for Sound Level, pass the instance `soundLevelListener` to `startSoundLevelDetection()` function
```java
Sensey.getInstance().startSoundLevelDetection(soundLevelListener);
```
+ To stop listening for Sound Level, pass the instance `soundLevelListener` to `stopSoundLevelDetection()` function
```java
Sensey.getInstance().stopSoundLevelDetection(soundLevelListener);
```

### Flip
+ Create an instance of FlipListener
```java
FlipDetector.FlipListener flipListener=new FlipDetector.FlipListener() {
    @Override public void onFaceUp() {
       // Device Facing up
    }

    @Override public void onFaceDown() {
      // Device Facing down
    }
};
```
+ Now to start listening for Flip gesture, pass the instance `flipListener` to `startFlipDetection()` function
```java
Sensey.getInstance().startFlipDetection(flipListener);
```

+ To stop listening for Flip gesture, pass the instance `flipListener` to `stopFlipDetection()` function
```java
Sensey.getInstance().stopFlipDetection(flipListener);
```


### RotationAngle
+ Create an instance of RotationAngleListener
```java
RotationAngleDetector.RotationAngleListener rotationAngleListener =new RotationAngleDetector.RotationAngleListener() {
    @Override
    public void onRotation(float angleInAxisX, float angleInAxisY, float angleInAxisZ) {
      // Do something with the angles, values are in degrees
  }
};
```
+ Now to start listening for RotationAngle gesture, pass the instance `rotationAngleListener` to `startRotationAngleDetection()` function
```java
Sensey.getInstance().startRotationAngleDetection(rotationAngleListener);
```

+ To stop listening for RotationAngle gesture, pass the instance `rotationAngleListener` to `stopRotationAngleDetection()` function
```java
Sensey.getInstance().stopRotationAngleDetection(rotationAngleListener);
```

### TiltDirection
+ Create an instance of TiltDirectionListener
```java
TiltDirectionDetector.TiltDirectionListener tiltDirectionListener=new TiltDirectionDetector.TiltDirectionListener() {
  @Override
  public void onTiltInAxisX(int direction) {
    // Do something with tilt direction on x-axis
  }

  @Override
  public void onTiltInAxisY(int direction) {
    // Do something with tilt direction on y-axis
  }

  @Override
  public void onTiltInAxisZ(int direction) {
    // Do something with tilt direction on z-axis
  }
};
```
where `direction` can have either of the value:`TiltDirectionDetector.DIRECTION_CLOCKWISE` or `TiltDirectionDetector.DIRECTION_ANTICLOCKWISE`

+ Now to start listening for TiltDirection gesture, pass the instance `TiltDirectionListener` to `startTiltDirectionDetection()` function
```java
Sensey.getInstance().startTiltDirectionDetection(TiltDirectionListener);
```

+ To stop listening for TiltDirection gesture, pass the instance `TiltDirectionListener` to `stopTiltDirectionDetection()` function
```java
Sensey.getInstance().stopTiltDirectionDetection(TiltDirectionListener);
```

### Orientation
+ Create an instance of OrientationListener
```java
OrientationDetector.OrientationListener orientationListener=new OrientationDetector.OrientationListener() {
  @Override public void onTopSideUp() {
     // Top side of device is up
  }

  @Override public void onBottomSideUp() {
     // Bottom side of device is up
  }

  @Override public void onRightSideUp() {
     // Right side of device is up
  }

  @Override public void onLeftSideUp() {
     // Left side of device is up       
  }
};
```
+ Now to start listening for Orientation gesture, pass the instance `orientationListener` to `startOrientationDetection()` function
```java
Sensey.getInstance().startOrientationDetection(orientationListener);
```

+ To stop listening for Orientation gesture, pass the instance `orientationListener` to `stopOrientationDetection()` function
```java
Sensey.getInstance().stopOrientationDetection(orientationListener);
```

### Proximity
+ Create an instance of ProximityListener
```java
ProximityDetector.ProximityListener proximityListener=new ProximityDetector.ProximityListener() {
   @Override public void onNear() {
        // Near to device
   }

   @Override public void onFar() {
        // Far from device
   }
};
```
+ Now to start listening for Orientation gesture, pass the instance `proximityListener` to `startProximityDetection()` function
```java
Sensey.getInstance().startProximityDetection(proximityListener);
```

+ To stop listening for Orientation gesture, pass the instance `proximityListener` to `stopProximityDetection()` function
```java
Sensey.getInstance().stopProximityDetection(proximityListener);
```

### Wave
+ Create an instance of WaveListener
```java
WaveDetector.WaveListener waveListener=new WaveDetector.WaveListener() {
   @Override public void onWave() {
        // Wave of hand gesture detected
   }
};
```
+ Now to start listening for Wave gesture, pass the instance `waveListener` to `startWaveDetection()` function
```java
Sensey.getInstance().startWaveDetection(waveListener);
```

+ To stop listening for Wave gesture, pass the instance `waveListener` to `stopWaveDetection()` function
```java
Sensey.getInstance().stopWaveDetection(waveListener);
```

### Light
+ Create an instance of LightListener
```java
LightDetector.LightListener lightListener=new LightDetector.LightListener() {
   @Override public void onDark() {
      // Dark
   }

   @Override public void onLight() {
      // Not Dark
   }
};
```
+ Now to start listening for Orientation gesture, pass the instance `lightListener` to `startLightDetection()` function
```java
Sensey.getInstance().startLightDetection(lightListener);
```

+ To stop listening for Orientation gesture, pass the instance `lightListener` to `stopLightDetection()` function
```java
Sensey.getInstance().stopLightDetection(lightListener);
```


### For Touch-based gestures

***IMPORTANT*** : Implement this to intercept touch actions in activity by overriding the `dispatchTouchEvent`.
```java
 @Override public boolean dispatchTouchEvent(MotionEvent event) {
    // Setup onTouchEvent for detecting type of touch gesture
    Sensey.getInstance().setupDispatchTouchEvent(event);
    return super.dispatchTouchEvent(event);
 }
```

### PinchScale
+ Create an instance of PinchScaleListener
```java
PinchScaleDetector.PinchScaleListener pinchScaleListener=new PinchScaleDetector.PinchScaleListener() {
   @Override public void onScale(ScaleGestureDetector scaleGestureDetector, boolean isScalingOut) {
        if (isScalingOut) {
           // Scaling Out;
        } else {
          // Scaling In
        }
   }

   @Override public void onScaleStart(ScaleGestureDetector scaleGestureDetector) {
          // Scaling Started
   }

   @Override public void onScaleEnd(ScaleGestureDetector scaleGestureDetector) {
          // Scaling Stopped
   }
};
```
+ Now to start listening for PinchScale gesture, pass the instance `pinchScaleListener` to `startPinchScaleDetection()` function
```java
Sensey.getInstance().startPinchScaleDetection(pinchScaleListener);
```

+ To stop listening for PinchScale gesture, simply call  `stopPinchScaleDetection()` function
```java
Sensey.getInstance().stopPinchScaleDetection();
```

> Don't forget to implement `dispatchTouchEvent()` as explained [here](https://github.com/nisrulz/sensey/wiki/Usage#for-touch-based-gestures)


### TouchType
+ Create an instance of TouchTypListener
```java
TouchTypeDetector.TouchTypListener touchTypListener=new TouchTypeDetector.TouchTypListener() {
   @Override public void onTwoFingerSingleTap() {
         // Two fingers single tap
   }

   @Override public void onThreeFingerSingleTap() {
         // Three fingers single tap
   }

   @Override public void onDoubleTap() {
         // Double tap
   }

   @Override public void onScroll(int scrollDirection) {
     switch (scrollDirection) {
      case TouchTypeDetector.SCROLL_DIR_UP:
        // Scrolling Up
        break;
      case TouchTypeDetector.SCROLL_DIR_DOWN:
        // Scrolling Down
        break;
      case TouchTypeDetector.SCROLL_DIR_LEFT:
        // Scrolling Left
        break;
      case TouchTypeDetector.SCROLL_DIR_RIGHT:
        // Scrolling Right
        break;
      default:
        // Do nothing
        break;
    }
   }

   @Override public void onSingleTap() {
         // Single tap
   }

   @Override public void onSwipe(int swipeDirection) {
     switch (swipeDirection) {
      case TouchTypeDetector.SWIPE_DIR_UP:
        // Swipe Up
        break;
      case TouchTypeDetector.SWIPE_DIR_DOWN:
        // Swipe Down
        break;
      case TouchTypeDetector.SWIPE_DIR_LEFT:
        // Swipe Left
        break;
      case TouchTypeDetector.SWIPE_DIR_RIGHT:
        // Swipe Right
        break;
      default:
        //do nothing
        break;
    }
   }

   @Override public void onLongPress() {
         // Long press
   }
};
```
+ Now to start listening for TouchType gesture, pass the instance `touchTypListener` to `startTouchTypeDetection()` function
```java
Sensey.getInstance().startTouchTypeDetection(touchTypListener);
```

+ To stop listening for TouchType gesture, simply call  `stopTouchTypeDetection()` function
```java
Sensey.getInstance().stopTouchTypeDetection();
```

> Don't forget to implement `dispatchTouchEvent()` as explained [here](https://github.com/nisrulz/sensey/wiki/Usage#for-touch-based-gestures)