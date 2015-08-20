
![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/cover-art.png)

#SimpleCropView

The SimpleCropView is an image cropping library for Android.<br>
It simplify your code for cropping image and provides easily customizable UI.<br><br>
Supported on API Level 9 and above.


![demo](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/gif/demo_basic_usage.gif)

## Download
Include the following dependency in your `build.gradle` file.

```
repositories {
    jcenter()
}
dependencies {
    compile 'com.isseiaoki:simplecropview:1.0.6'
}
```

##Basic Usage

#####Add the `com.isseiaoki.simplecropview.CropImageView` to your layout XML file.

>**NOTE:** The image is scaled to fit the size of the view by maintaining the aspect ratio. `WRAP_CONTENT` will be ignored.

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:layout_width="match_parent"
              android:layout_height="match_parent"
              android:orientation="vertical">

    <com.isseiaoki.simplecropview.CropImageView
        android:id="@+id/cropImageView"
        xmlns:custom="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        android:layout_height="250dp"
        android:padding="16dp"
        custom:cropMode="ratio_1_1"
        />

    <Button
        android:id="@+id/crop_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:layout_margin="16dp"
        android:text="CROP"
        />

    <ImageView
        android:id="@+id/croppedImageView"
        android:layout_margin="16dp"
        android:layout_gravity="center"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        />

</LinearLayout>
```


#####Set image, and get cropped image.


```java
public class MainActivity extends Activity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        final CropImageView cropImageView = (CropImageView)findViewById(R.id.cropImageView);
        final ImageView croppedImageView = (ImageView)findViewById(R.id.croppedImageView);

        // Set image for cropping
        cropImageView.setImageBitmap(BitmapFactory.decodeResource(getResources(), R.mipmap.sample5));
        
        Button cropButton = (Button)findViewById(R.id.crop_button);
        cropButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // Get cropped image, and show result.
                croppedImageView.setImageBitmap(cropImageView.getCroppedBitmap());
            }
        });
    }

}
```

For a working implementation of this project see the `simplecropview-sample` folder.


##Customization

[![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/thumbnails/thumb1.jpg)](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/showcase1.jpg)
[![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/thumbnails/thumb3.jpg)](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/showcase3.jpg)
[![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/thumbnails/thumb4.jpg)](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/showcase4.jpg)
[![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/thumbnails/thumb5.jpg)](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/showcase5.jpg)
[![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/thumbnails/thumb6.jpg)](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/showcase6.jpg)
[![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/thumbnails/thumb7.jpg)](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/device-art/showcase7.jpg)

###CropMode

The option to adjust aspect ratio for cropping image.

```java
CropImageView cropImageView = (CropImageView)findViewById(R.id.cropImageView);
cropImageView.setCropMode(CropImageView.CropMode.RATIO_16_9);
```

![demo](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/gif/demo_crop_mode.gif)

>**Values:**
>```
RATIO_4_3, RATIO_3_4, RATIO_1_1, RATIO_16_9, RATIO_9_16, RATIO_FIT_IMAGE, RATIO_FREE
```

>`RATIO_FREE`: *This mode does not fix frame aspect ratio.*<br>
`RATIO_X_Y`: *Fixed aspect ratio mode. ratioX:ratioY = X:Y.*<br>
`RATIO_FIT_IMAGE`: *Fixed aspect ratio mode. ratioX:ratioY = (image width):(image height).*

>If you need other aspect ratio, use `setCustomRatio(int ratioX, int ratioY);`

###MinimumFrameSize
The SimpleCropView supports the minimum size of the image cropping frame in dp.<br>
It avoid that the image cropping frame size become smaller than the minimum size.

```java
CropImageView cropImageView = (CropImageView)findViewById(R.id.cropImageView);
cropImageView.setMinFrameSizeInDp(100);
```

![demo](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/gif/demo_minimum_frame_size.gif)

###Color

```java
CropImageView cropImageView = (CropImageView)findViewById(R.id.cropImageView);
cropImageView.setBackgroundColor(0xFFFFFFFB);
cropImageView.setOverlayColor(0xAA1C1C1C);
cropImageView.setFrameColor(getResources().getColor(R.color.frame));
cropImageView.setHandleColor(getResources().getColor(R.color.handle));
cropImageView.setGuideColor(getResources().getColor(R.color.guide));
```

![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/graphic/color-attributes.png)

###Stroke Weight & Handle Size

```java
CropImageView cropImageView = (CropImageView)findViewById(R.id.cropImageView);
cropImageView.setFrameStrokeWeightInDp(1);
cropImageView.setGuideStrokeWeightInDp(1);
cropImageView.setHandleSizeInDp(getResources().getDimension(R.dimen.handle_size));
```

![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/graphic/size-attributes.png)

###Handle Touch Padding

If you want some additinal touch area for the image cropping frame handle,<br>
`setTouchPaddingInDp(int dp) ` may help you.

```java
CropImageView cropImageView = (CropImageView)findViewById(R.id.cropImageView);
cropImageView.setTouchPadding(16);
```

![](https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/graphic/handle-touch-padding.png)

###Handle & Guide ShowMode

```java
CropImageView cropImageView = (CropImageView)findViewById(R.id.cropImageView);
cropImageView.setHandleShowMode(CropImageView.ShowMode.SHOW_ALWAYS);
cropImageView.setGuideShowMode(CropImageView.ShowMode.SHOW_ON_TOUCH);
```

<table>
<tr>
<td><b>Handle ShowMode</b></td>
<td><b>Guide ShowMode</b></td>
<td><b>Appearance</b></td>
</tr>
<tr>
<td>SHOW_ALWAYS</td>
<td>SHOW_ALWAYS</td>
<td><img src="https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/graphic/show_handle_and_guide.jpg" width="100%"></td>
</tr>
<tr>
<td>NOT_SHOW</td>
<td>NOT_SHOW</td>
<td><img src="https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/graphic/not_show_handle_and_guide.jpg" width="100%"></td>
</tr>
<tr>
<td>SHOW_ALWAYS</td>
<td>NOT_SHOW</td>
<td><img src="https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/graphic/show_handle_only.jpg" width="100%"></td>
</tr>
<tr>
<td>SHOW_ALWAYS</td>
<td>SHOW_ON_TOUCH</td>
<td><img src="https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/gif/demo_guide_show_on_touch.gif" width="100%"></td>
</tr>
<tr>
<td>SHOW_ON_TOUCH</td>
<td>NOT_SHOW</td>
<td><img src="https://raw.github.com/wiki/IsseiAoki/SimpleCropView/images/gif/demo_handle_show_on_touch.gif" width="100%"></td>
</tr>
</table>

>**Values:**
>```
SHOW_ALWAYS, NOT_SHOW, SHOW_ON_TOUCH
```

##XML Attributes
XML code sample here.

```xml
    <com.isseiaoki.simplecropview.CropImageView
        android:id="@+id/cropImageView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:padding="32dp"
        custom:imgSrc="@mipmap/ic_launcher"
        custom:cropMode="ratio_fit_image"
        custom:minFrameSize="50dp"
        custom:backgroundColor="@color/background_material_dark"
        custom:overlayColor="#66000000"
        custom:frameColor="@android:color/white"
        custom:handleColor="@android:color/white"
        custom:guideColor="#BBFFFFFF"
        custom:frameStrokeWeight="3dp"
        custom:guideStrokeWeight="1dp"
        custom:handleSize="32dp"
        custom:touchPadding="0dp"
        custom:guideShowMode="not_show"
        custom:handleShowMode="show_always"
        custom:cropEnabled="true"
        />
```

<table>
	<tr>
		<td><center><b>XML Attribute</b></center></td>
		<td><center><b>Related Method</b></center></td>
		<td><center><b>Description</b></center></td>
	</tr>
	<tr>
		<td>custom:imgSrc</td>
		<td>setImageResource(int resId)<br>setImageBitmap(Bitmap bitmap)</td>
		<td>Set source image.</td>
	</tr>
	<tr>
		<td>custom:cropMode</td>
		<td>setCropMode(CropImageView.CropMode mode)</td>
		<td>Set crop mode.<i><br><br>
・whether to fix the aspect ratio of the image cropping frame
<br>・the aspect ratio of the image cropping frame for fixed-aspect-ratio</i></td>
	</tr>
		<tr>
		<td>custom:minFrameSize</td>
		<td>setMinFrameSizeInDp(int minDp)</td>
		<td>Set the image cropping frame minimum size in density-independent pixels.</td>
	</tr>
	<tr>
		<td>custom:backgroundColor</td>
		<td>setBackgroundColor(int bgColor)</td>
		<td>Set view background color.</td>
	</tr>
	<tr>
		<td>custom:overlayColor</td>
		<td>setOverlayColor(int overlayColor)</td>
		<td>Set image overlay color.</td>
	</tr>
	<tr>
		<td>custom:frameColor</td>
		<td>setFrameColor(int frameColor)</td>
		<td>Set the image cropping frame color.</td>
	</tr>
	<tr>
		<td>custom:handleColor</td>
		<td>setHandleColor(int frameColor)</td>
		<td>Set the handle color.</td>
	</tr>
	<tr>
		<td>custom:guideColor</td>
		<td>setGuideColor(int frameColor)</td>
		<td>Set the guide color.</td>
	</tr>
	<tr>
		<td>custom:handleSize</td>
		<td>setHandleSizeInDp(int handleDp)</td>
		<td>Set handle radius in density-independent pixels.</td>
	</tr>
	<tr>
		<td>custom:touchPadding</td>
		<td>setTouchPaddingInDp(int paddingDp)</td>
		<td>Set the image cropping frame handle touch padding(touch area) in density-independent pixels.<br><br><i>handle touch area : a circle of radius R.<br>(R = handle size + touch padding)</i></td>
	</tr>

	<tr>
		<td>custom:frameStrokeWeight</td>
		<td>setFrameStrokeWeightInDp(int weightDp)</td>
		<td>Set frame stroke weight in density-independent pixels.</td>
	</tr>
	<tr>
		<td>custom:guideStrokeWeight</td>
		<td>setGuideStrokeWeightInDp(int weightDp)</td>
		<td>Set guideline stroke weight in density-independent pixels.</td>
	</tr>
		<tr>
		<td>custom:guideShowMode</td>
		<td>setGuideShowMode(CropImageView.ShowMode mode)</td>
		<td>Set guideline show mode.<br> <i>(show_always/not_show/show_on_touch)</i></td>
	</tr>
	<tr>
		<td>custom:handleShowMode</td>
		<td>setHandleShowMode(CropImageView.ShowMode mode)</td>
		<td>Set handle show mode.<br><i>(show_always/not_show/show_on_touch)</i></td>
	</tr>
	<tr>
		<td>custom:cropEnabled</td>
		<td>setCropEnabled(boolean enabled)</td>
		<td>Set whether to show the image cropping frame.</td>
	</tr>
	
</table>


## License
```
The MIT License (MIT)

Copyright (c) 2015 Issei Aoki

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Author
[IsseiAoki](https://github.com/IsseiAoki)

## Contact
i.greenwood.dev@gmail.com