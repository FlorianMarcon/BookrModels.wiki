# TIPS

## Bug Android Compilation 
```
import android.support.annotation.Nullable;
```

run
```
npx jetify
```

## Bug Xcode n'affiche pas le images - Mardi 29 Septembre

Dans le fichier **RCTUIImageViewAnimated.m**

Changer la fonction 
```
- (void)displayLayer:(CALayer *)layer
{
    if (_currentFrame) {
      layer.contentsScale = self.animatedImageScale;
      layer.contents = (__bridge id)_currentFrame.CGImage;
    }
}
```
par 
```
- (void)displayLayer:(CALayer *)layer
{
    if (_currentFrame) {
        layer.contentsScale = self.animatedImageScale;
        layer.contents = (__bridge id)_currentFrame.CGImage;
    } else {
        [super displayLayer:layer];
    }
}
```
