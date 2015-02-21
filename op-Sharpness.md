Estimate 'sharpness' of an input image. See [fpd-vision XP005](https://github.com/firepick1/fpd-vision/tree/master/XP005-focal-range) for more information.

The code is based on MATLAB [scripts](http://www.mathworks.com/matlabcentral/fileexchange/27314-focus-measure) of several state-of-the-art focus measurement methods. The author of the scripts is Said Pertuz (see below for copyright notice).

# Methods
The following methods are implemented

## GRAS - Absolute squared gradient

A.M. Eskicioglu and P. S. Fisher. Image quality measures and their performance. Transactions on Communications, 43(12):2959-2965, 1995

<pre>
        Ix = diff(Image, 1, 2);
        FM = Ix.^2;
        FM = mean2(FM);
</pre>

## LAPE - Energy of laplacian

Murali Subbarao, Tae Choi, Arman Nikzad. Focusing Techniques. Journal of Optical Engineering. 32:2824-2836, 1992

<pre>
        LAP = fspecial('laplacian');
        FM = imfilter(Image, LAP, 'replicate', 'conv');
        FM = mean2(FM.^2);
</pre>

@@LAPM - Modified Laplacian

Shree K. Nayar. Shape from Focus. Technical Report. Carnegie Mellon University. 1989

<pre>
        M = [-1 2 -1];        
        Lx = imfilter(Image, M, 'replicate', 'conv');
        Ly = imfilter(Image, M', 'replicate', 'conv');
        FM = abs(Lx) + abs(Ly);
        FM = mean2(FM);
</pre>

# Pipeline
<pre> {"op":"sharpness", "method":"GRAS"}</pre>
* **method** which method to use

# Stage Model
<pre>
{
  "s1":{
    "sharpness":13.503684210526316
  }
}
</pre>
* **sharpness** computed sharpness

# Example with GRAS method
<pre>firesight -i img/cam.jpg -p json/sharpness.json</pre>
<pre>
  "s1":{
    "sharpness":6.0882352941176467
  }
</pre>

# Copyright for the original MATLAB scripts
Copyright (c) 2010, Said Pertuz
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are
met:

* Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
* Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE
LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.