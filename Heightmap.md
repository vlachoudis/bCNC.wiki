<div class="comment-body markdown-body markdown-format js-comment-body">
          
It's a porting of <a href="http://www.linuxcnc.org/docs/2.4/html/gui_image-to-gcode.html">image2gcode</a> from LinuxCNC and another python implementation from scorch: <a href="http://www.scorchworks.com/Dmap2gcode/dmap2gcode.html">dmap2gcode</a> <br>
It takes an image and creates a height pocketing using darkest area as deeper and lighter area as higher. Here is a fast test (bad quality):</p>

<p>From:<br>
<a href="https://cloud.githubusercontent.com/assets/1007007/11279457/1a5752f2-8ef1-11e5-8f64-a48d1d78f612.jpg" target="_blank"><img src="https://cloud.githubusercontent.com/assets/1007007/11279457/1a5752f2-8ef1-11e5-8f64-a48d1d78f612.jpg" alt="dame" style="max-width:100%;"></a><br>
To:<br>
<a href="https://cloud.githubusercontent.com/assets/1007007/11279517/6d65b952-8ef1-11e5-97ba-d855abe34dfb.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/1007007/11279517/6d65b952-8ef1-11e5-97ba-d855abe34dfb.PNG" alt="wp_20151119_15_02_05_pro" style="max-width:100%;"></a></p>

<p>or from this:<br>
<a href="https://cloud.githubusercontent.com/assets/1007007/11279543/8a44949e-8ef1-11e5-8a17-1e4cb0b55915.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/1007007/11279543/8a44949e-8ef1-11e5-8a17-1e4cb0b55915.PNG" alt="bcnc" style="max-width:100%;"></a></p>

<p>to this:</p>

<p><a href="https://cloud.githubusercontent.com/assets/1007007/11279726/7c46570a-8ef2-11e5-9a56-0d4f3873d6f1.png" target="_blank"><img src="https://cloud.githubusercontent.com/assets/1007007/11279726/7c46570a-8ef2-11e5-9a56-0d4f3873d6f1.png" alt="screenshot 2015-11-19 19 17 10" style="max-width:100%;"></a></p>

<p>and this:</p>

<p><a href="https://cloud.githubusercontent.com/assets/1007007/11279773/c34f7924-8ef2-11e5-9eee-479b257281e0.PNG" target="_blank"><img src="https://cloud.githubusercontent.com/assets/1007007/11279773/c34f7924-8ef2-11e5-9eee-479b257281e0.PNG" alt="wp_20151119_19_18_18_pro" style="max-width:100%;"></a></p>

<p>It needs PIL and try to use numpy if installed.</p>


      </div>