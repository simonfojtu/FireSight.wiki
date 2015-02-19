Estimate 'sharpness' of an input image. See [fpd-vision XP005](https://github.com/firepick1/fpd-vision/tree/master/XP005-focal-range) for more information.

### Methods
The following methods are implemented

* GRAS - Absolute squared gradient

A.M. Eskicioglu and P. S. Fisher. Image quality measures and their performance. Communications, IEEE Transactions on, 43(12):2959–2965, 1995

<pre>
        Ix = diff(Image, 1, 2);
        FM = Ix.^2;
        FM = mean2(FM);
</pre>

+ LAPE - Energy of laplacian [Subbarao92a]

<pre>
        LAP = fspecial('laplacian');
        FM = imfilter(Image, LAP, 'replicate', 'conv');
        FM = mean2(FM.^2);
</pre>

- TEST

#### Pipeline
<pre> {"op":"sharpness", "method":"GRAS"}</pre>
* **method** which method to use

#### Stage Model
<pre>
{
  "s1":{
    "sharpness":13.503684210526316
  }
}
</pre>
* **sharpness** computed sharpness

#### Example with GRAS method
<pre>firesight -i img/cam.jpg -p json/sharpness.json</pre>
<pre>
  "s1":{
    "sharpness":6.0882352941176467
  }
</pre>