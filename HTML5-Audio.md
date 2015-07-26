<div class="col-lg-10 col-md-10 col-sm-12 main"><div>

<h1>HTML5 <span class="color_h1">Audio</span></h1>

<hr><p class="intro">HTML5 provides a standard for playing audio files.</p>
<hr><h2>Audio on the Web</h2>
<p>Before HTML5, there was no standard for playing audio files on a web page.</p>
<p>Before HTML5, audio 
files could only be played with a plug-in (like flash).</p>
<p>The HTML5 &lt;audio&gt; element specifies a standard way to embed audio 
in a web page.</p>
<hr>

<h2>Browser Support</h2>
<p>The numbers in the table specify the first browser version that fully supports the 
&lt;audio&gt; element.</p>
<table class="browserref notranslate">
  <tbody><tr>
    <th style="width:20%;font-size:16px;text-align:left;">Element</th>
    <th style="width:16%;" class="bsChrome" title="Chrome"></th>
    <th style="width:16%;" class="bsIE" title="Internet Explorer"></th>
    <th style="width:16%;" class="bsFirefox" title="Firefox"></th>
    <th style="width:16%;" class="bsSafari" title="Safari"></th>
    <th style="width:16%;" class="bsOpera" title="Opera"></th>                
  </tr>
  <tr>
    <td style="text-align:left;">&lt;audio&gt;</td>
    <td>4.0</td>
    <td>9.0</td>
    <td>3.5</td>
    <td>4.0</td>
    <td>10.5</td>
  </tr>
  </tbody></table>
<hr>

<h2>The HTML &lt;audio&gt; Element</h2>
<p>To play an audio file in HTML, use the <strong>&lt;audio&gt;</strong> element:</p>
<div class="example">
<h2 class="example">Example</h2>
<div class="example_code notranslate htmlHigh">
	<span class="highLT">&lt;</span><span class="highELE">audio</span> <span class="highATT">controls</span><span class="highGT">&gt;</span><br>
&nbsp; <span class="highLT">&lt;</span><span class="highELE">source</span> <span class="highATT">src=</span><span class="highVAL">"horse.ogg"</span> <span class="highATT">type=</span><span class="highVAL">"audio/ogg"</span><span class="highGT">&gt;</span><br>
&nbsp; <span class="highLT">&lt;</span><span class="highELE">source</span> <span class="highATT">src=</span><span class="highVAL">"horse.mp3"</span> <span class="highATT">type=</span><span class="highVAL">"audio/mpeg"</span><span class="highGT">&gt;</span><br>
	Your browser does not support the audio element.<br>
	<span class="highLT">&lt;</span><span class="highELE">/audio</span><span class="highGT">&gt;</span>
</div>
<br>

</div>
<hr><h2>HTML Audio - How It Works</h2>

<p>The <strong>controls</strong> attribute adds audio controls, like play, pause, and volume.</p>
<p>Text between the &lt;audio&gt; and &lt;/audio&gt; tags will display in browsers that do not 
support the &lt;audio&gt; element.</p>
<p>Multiple <strong>&lt;source&gt;</strong> elements can link to 
different audio 
files. The browser will use the first recognized format.</p>
<hr><h2>HTML Audio - Browser Support</h2>
<p>Currently, there are 3 supported file formats for the &lt;audio&gt; element: MP3, Wav, and Ogg:</p>
<table class="reference notranslate">
<tbody><tr>
<th style="width:25%">Browser</th>
<th style="width:25%">MP3</th>
<th style="width:25%">Wav</th>
<th style="width:25%">Ogg</th>
</tr>
<tr>
<td>Internet Explorer</td>
<td>YES</td>
<td>NO</td>
<td>NO</td>
</tr>
<tr>
<td>Chrome</td>
<td>YES</td>
<td>YES</td>
<td>YES</td>
</tr>
<tr>
<td>Firefox</td>
<td>YES</td>
<td>YES</td>
<td>YES</td>
</tr>
<tr>
<td>Safari</td>
<td>YES</td>
<td>YES</td>
<td>NO</td>
</tr>
<tr>
<td>Opera</td>
<td>YES</td>
<td>YES</td>
<td>YES</td>
</tr>
</tbody></table>
<hr><h2>HTML Audio - Media Types</h2>
<table class="reference notranslate">
<tbody><tr>
<th style="width:50%">File Format</th>
<th style="width:50%">Media Type</th>
</tr>
<tr>
<td>MP3</td>
<td>audio/mpeg</td>
</tr>
<tr>
<td>Ogg</td>
<td>audio/ogg</td>
</tr>
<tr>
<td>Wav</td>
<td>audio/wav</td>
</tr>
</tbody></table>
<hr>

<h2>HTML Audio - Methods, Properties, and Events</h2>
<p>HTML5 defines DOM methods, properties, and events for the &lt;audio&gt; element.</p>
<p>This allows you to load, play, and pause audios, as well as setting duration and volume.</p>
<p>There are also DOM events that can notify you when an audio begins to play, is paused, etc.</p>
<p>For a full DOM reference, go to our <a href="#">HTML5 Audio/Video DOM Reference</a>.</p>
<hr><h2>HTML5 Audio Tags</h2>

<table class="reference notranslate">
<tbody><tr>
<th style="width:150px">Tag</th>
<th>Description</th>
</tr>
<tr>
<td><a href="#">&lt;audio&gt;</a></td>
<td>Defines sound content</td>
</tr>
<tr>
<td><a href="#">&lt;source&gt;</a></td>
<td>Defines multiple media resources for media elements, such as &lt;video&gt; and 
&lt;audio&gt;</td>
</tr>
</tbody></table>
      
<br>


<h3><a href="http://www.w3schools.com/html/html5_audio.asp">&lt;www.w3schools.com&gt;</a></h3>
   </div>