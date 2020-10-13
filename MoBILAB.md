See [Notes](/EEGLAB_Mobilab_notes "wikilink") about current meetings and
test data.

Mobilab is a multimodal data browser and motion capture data
preprocessor for XDF format data.

<center>

[<File:ms_browser.png>](/File:ms_browser.png "wikilink")

</center>

Introduction
------------

A new paradigm for human brain imaging, mobile brain/body imaging
(MoBI), involves synchronous collection of human brain activity (via
electroencephalography, EEG), behavior (via body motion capture, eye
tracking, etc.) and environmental events (via scene and experimental
event recording) to study the joint brain / body dynamics supporting
natural human cognition, i.e., motivated human actions and interactions
in natural 3-D environments (Makeig et al., 2009). Processing complex,
concurrent, multi-modal, and multi-rate data streams requires a signal
processing environment quite different from environments designed to
process single-modality time series data.

MoBILAB Toolbox for MATLAB was designed in 2011 by Alejandro Ojeda with
Nima Bigdley Shamlo, and Christian Kothe in consultation with Arnaud
Delorme and Scott Makeig, to support the Mobile Brain/Body imaging
(MoBI) paradigm ([Makeig et al.,
2009](http://sccn.ucsd.edu/~scott/pdf/IJP08_share.pdf)). Since then, the
software has evolved from a simple plug-in that bridged multi-modal data
collection systems with EEGLAB software environment ([Delorme & Makeig,
2004](http://sccn.ucsd.edu/~scott/pdf/EEGLAB04.pdf)), to a standalone,
open source, cross platform toolbox operating on MATLAB (The Mathworks,
Inc.) that supports analysis and visualization of any combination of
synchronously recorded brain, body, behavioral, and environmental data,
designed primarily to enable joint analyses of EEG, body motion, and
other behavioral data streams.

To make working with concurrent data streams of different modalities as
simple as possible, MoBILAB exploits object-oriented programming (oop)
to ease supporting new data types. In contrast to the common practice of
representing data streams as in-memory variables in MATLAB workspace,
MoBILAB uses memory-mapped data files to make it possible to process
data streams of virtually any size without requiring large amounts of
random access memory (RAM) and without compromising performance.
Currently MoBILAB includes classes designed for holding, analyzing and
visualizing EEG, motion capture, eye tracking, and force plate data as
well as for recorded audio and video. These classes include methods
(functions acting on class properties) for filters, time derivatives,
wavelet time-frequency decomposition, independent component analysis
(ICA), principal component analysis (PCA), and realistic electrical
forward head and inverse EEG source modeling.



References
----------

Makeig S, Gramann K, Jung T-P, Sejnowski TJ, Poizner (2009). [Linking
brain, mind and behavior: The promise of mobile brain/body imaging
(MoBI)](https://sccn.ucsd.edu/~scott/pdf/IJP08_share.pdf). International
Journal of Psychophysiology 73:985-100.

Delorme A, Makeig S, [EEGLAB: an open source toolbox for analysis of
single-trial EEG dynamics including independent component
analysis](http://sccn.ucsd.edu/~scott/pdf/EEGLAB04.pdf) (2004) Journal
of Neuroscience Methods 134:9-21.

A Ojeda, N Bigdely-Shamlo, S Makeig. [MoBILAB: An open source toolbox
for analysis and visualization of mobile brain/body imaging
data](https://sccn.ucsd.edu/~scott/pdf/Ojeda_MoBILAB14.pdf). Frontiers
in Human Neuroscience, 2014.

See also:
1) [the EEGLAB Home pages](https://sccn.ucsd.edu/wiki/EEGLAB/),
2) the [LabStreamingLayer software
distribution](https://github.com/sccn/labstreaminglayer), and
3) its [mulitmodal, extensible XDF data
format](https://github.com/sccn/xdf).


Shortcut to practical chapters
------------------------------

The following tutorials are available:
Run MoBILAB from the MoBILAB GUI: [MoBILAB
operation](http://sccn.ucsd.edu/wiki/Mobilab_software/MoBILAB_toolbox_tutorial)
Run MoBILAB from the Matlab command line: [MoBILAB
commands](http://sccn.ucsd.edu/wiki/Mobilab_software/MoBILAB_from_the_command_line)
Head model module: <https://github.com/aojeda/headModel>


Download MoBILAB Toolbox
------------------------

MoBILAB toolbox is hosted on GitHub:
[<https://github.com/aojeda/mobilab>](https://github.com/aojeda/mobilab)


How to reference this software
------------------------------

If you use this toolbox please cite our
[paper](https://www.frontiersin.org/articles/10.3389/fnhum.2014.00121/full).


MATLAB Object-Oriented Programming, an overview
-----------------------------------------------

The MATLAB language enables the creation of programs using both
procedural and object-oriented techniques.

<b>Procedural programming</b> typically represents data as individual
variables or field of a structure and implements operations as functions
that take the variables as arguments. Programs typically call a sequence
of functions, each one of which is passed data and then returns modified
data. As functions become too large and complex, a common approach is to
break them into smaller functions. However, as the number of functions
becomes large, designing and managing the data passed to functions
becomes difficult and error prone.

<b>Object oriented programming</b> or <b>OOP</b> tries to overcome this
issue identifying commonalities, differences, and interacting pieces of
the software and encapsulates them in classes. As a real-life system can
be decomposed into objects (example: car -\> engine -\> fuel system -\>
oxygen sensor), one piece of software can be decoupled into modules
defined by natural logical boundaries. These modules (objects) provide
interfaces by means of which they can interact with other modules (other
objects or functions).

For more information about MATLAB OOP see [MATLAB
reference](http://www.mathworks.com/help/matlab/object-oriented-programming.html).

### OOP basic definitions

A class describes a set of objects with common characteristics. Objects
are specific instances of a class as variable **a** may be from the
built-in class single, double, or char ([see example
here](http://www.mathworks.com/help/matlab/matlab_oop/classes-in-the-matlab-language.html)).
Objects from the same class may differ in the data contained in their
properties but the functions defining how they operate on them and
interact with external parameters may be common for all instances of a
given class, these functions are called methods.

In MATLAB one might organize classes in hierarchies, this facilitates
reusing the code and solutions to design problems that have been already
solved. MoBILAB is been implemented using the following class
hierarchies: 1) data sources: for importing data from different
acquisition systems, 2) stream objects: for analysis of different types
of MoBI data on continuous time, 3) epoch objects: for more traditional
ERP analysis, and 4) stream browsers: for visualization and annotation
of the different data-types.



<u>Note for users not familiar with OOP:</u> I heard somewhere a remark
that I found very true -- paraphrased goes like this: It is OK if at
first glance a new language looks alien to you -- every new language
does until we get used to it (unless that language is Perl).
Fortunately, MATLAB oop is much easier than Perl.



MoBILAB software architecture
-----------------------------

MoBILAB software is built from three independent functional modules: 1)
data-specific objects that "know" what to do with their data set, 2) a
datasource object that reads different data formats (locally or
remotely) and serves the independent files to the data-specific objects,
and 3) an object called "mobilab" that lives in MATLAB's workspace, this
object is in charge of controlling the GUI and drawing data-dependent
menus depending on the information provided by the datasource. The
design concept is to decouple modules that are independent (such as the
gui, file formats, and data processing) so each of them can be replaced,
extended, or re-implemented without making dramatic changes to the whole
system, e.g., preserving very large, still-stable parts of the code. The
figure below shows a schematic of this architecture:

<center>

[600 x 480](/File:mobilab_arquitecture.png "wikilink")

</center>

**Figure 1**: This figure shows the architecture of the MoBILAB toolbox.
From left to right: Through the MoBILAB GUI new or existent datasets can
be loaded, depending on their format (i.e., LSL, EEGLAB, MoBILAB,
DataRiver, etc.) . A corresponding <b>datasource</b> is instantiated.
This object "knows" how to read system-specific formats; it identifies
the different streams of data and creates data-specific objects to
handle them. Each data-specific object (or stream object) defines
methods for processing and visualization of the data it handles. The
arrows show that each module can communicate bi-directionally with any
other it interfaces with. Each stream object handles two files, a header
that provides the metadata that informs its properties and a binary file
that is memory mapped, allowing its data (no matter how large) to be
accessed through its *data* field.


MoBILAB classes
---------------

This section presents a brief definition of each class used in MoBILAB
plus an example showing how to use and extend them. These classes are
listed in the table below; clicking on a class will jump to its
documentation.

| Class name                                                                          | Inherit from                                                                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|-------------------------------------------------------------------------------------|-------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [mobilabApplication](http://sccn.ucsd.edu/wiki/Mobilab_software#mobilabApplication) | [handle](http://www.mathworks.com/help/matlab/ref/handle.html)                | The role of the class <b>mobilabApplication</b> is to control the graphic user interface (gui). The gui is created at time of execution by embedding a Java JTree component in the main window. This interactive tree is created to display parent-child relationships between the objects provided by the dataSource. Then a context menu is constructed for each object (element on the tree); this exposes different options for computation, annotation , and visualization. |
| [dataSource](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSource)                 | [handle](http://www.mathworks.com/help/matlab/ref/handle.html)                | This abstract class serves as a base for classes that implement interfaces between data acquisition systems and MoBILAB toolbox.                                                                                                                                                                                                                                                                                                                                                 |
| dataSourceXDF                                                                       | [dataSource](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSource)           | Imports into MoBILAB files recorded by the Lab Streaming Layer software framework ([LSL](https://code.google.com/p/labstreaminglayer)) library and saved in xdf or xdfz format ([XDF format](http://code.google.com/p/xdf))                                                                                                                                                                                                                                                      |
| [dataSourceSET](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSourceSET)           | [dataSource](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSource)           | Imports EEGLAB set files into MoBILAB. If the set file contains an ICA decomposition it creates two objects, one for EEG and the other (its child) for the ICA data.                                                                                                                                                                                                                                                                                                             |
| [dataSourceMoBI](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSourceMoBI)         | [dataSource](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSource)           | Reads into MoBILAB the content of a folder containing MoBILAB files.                                                                                                                                                                                                                                                                                                                                                                                                             |
| [dataSourceDRF](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSourceDRF)           | [dataSource](http://sccn.ucsd.edu/wiki/Mobilab_software#dataSource)           | Imports into MoBILAB (earlier) files recorded by Datariver saved in drf format.                                                                                                                                                                                                                                                                                                                                                                                                  |
| [coreStreamObject](http://sccn.ucsd.edu/wiki/Mobilab_software#coreStreamObject)     | [handle](http://www.mathworks.com/help/matlab/ref/handle.html)                | Serves as a base to all objects that represent data in continuous time (i.e., not 'epoched' into a concatenated set of event-related data epochs).                                                                                                                                                                                                                                                                                                                               |
| [dataStream](http://sccn.ucsd.edu/wiki/Mobilab_software#dataStream)                 | coreStreamObject                                                              | Serves as base class to all objects representing any modality of time series data. Defines methods for re-sampling, smoothing, filtering, plotting, fft and time frequency analysis.                                                                                                                                                                                                                                                                                             |
| [eeg](http://sccn.ucsd.edu/wiki/Mobilab_software#eeg)                               | dataStream, [headModel](http://sccn.ucsd.edu/wiki/Mobilab_software/headModel) | Defines analysis methods that operate exclusively on EEG data.                                                                                                                                                                                                                                                                                                                                                                                                                   |
| [headModel](http://sccn.ucsd.edu/wiki/Mobilab_software/headModel)                   | [handle](http://www.mathworks.com/help/matlab/ref/handle.html)                | Implements methods for solving EEG forward and inverse problems.                                                                                                                                                                                                                                                                                                                                                                                                                 |
| icaFields                                                                           | [handle](http://www.mathworks.com/help/matlab/ref/handle.html)                | Defines the the ICA fields used in the EEGLAB EEG data structure.                                                                                                                                                                                                                                                                                                                                                                                                                |
| [icaEEG](http://sccn.ucsd.edu/wiki/Mobilab_software#icaEEG)                         | eeg, icaFields                                                                | Serves as a placeholder for ICA analysis of EEG data. Derived from the <b>eeg</b> class incorporating its ICA fields.                                                                                                                                                                                                                                                                                                                                                            |
|                                                                                     |                                                                               |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |



### mobilabApplication

The role of the class mobilabApplication is to control the graphical
user interface (gui). The gui is created on execution time by embedding
a Java JTree component in the main window. This interactive tree is
created to display parent-child relationships between the objects
provided by the dataSource. Then, a context menu is constructed per
object (element on the tree) exposing different options for computation,
annotation, and visualization. MoBILAB toolbox can be launched running
the command **runmobilab** or if it is working as a plugin for EEGLAB,
clicking on the menu File - Import data -\> Into MoBILAB, which also
runs underneath the command **runmobilab**. This command creates an
instance of the class on the workspace called **mobilab**. Although when
an object, as a variable, could have any name, we will stick to the
convention of calling 'mobilab' to objects from this class.

#### Properties

| Property name | Type       | Description                                                     |
|---------------|------------|-----------------------------------------------------------------|
| allStreams    | dataSource | Data source object containing a list of stream objects.         |
| doc           | string     | URL of the documentation online.                                |
| path          | string     | Path to the directory where MoBILAB toolbox is being installed. |

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>gui</p></td>
<td><p>Pops up the graphic user interface.</p></td>
<td><p>None</p></td>
<td><p>Handle of the window.</p></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a> </span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true"></a><span class="va">mobilab</span>.<span class="va">gui</span><span class="op">;</span></span></code></pre></div>
<p><a href="/Image:mobilab_gui.png" title="wikilink">Image:mobilab_gui.png</a></p></td>
</tr>
<tr class="even">
<td><p>isGuiActive</p></td>
<td><p>Returns the handle to the gui if the window exist.</p></td>
<td><p>None</p></td>
<td><p>The handle of the window.</p></td>
<td><div class="sourceCode" id="cb2"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true"></a> <span class="kw">if</span> <span class="va">mobilab</span>.<span class="va">isGuiActive</span><span class="op">,</span> <span class="va">disp</span>(<span class="ss">&#39;The gui is active.&#39;</span>)<span class="op">;</span><span class="kw">end</span> </span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>initStatusbar</p></td>
<td><p>Initialize a status and progress bars.</p></td>
<td><dl>
<dt></dt>
<dd><strong>mn</strong>: lower bound of the progress bar (integer)
</dd>
<dd><strong>mx</strong>: upper bound of the progress bar (integer)
</dd>
<dd><strong>msg</strong>: status (string)
</dd>
</dl></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb3"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true"></a> </span>
<span id="cb3-2"><a href="#cb3-2" aria-hidden="true"></a><span class="co">% This code is executed from inside the method &#39;filter&#39; of the class &#39;dataStream&#39;. </span></span>
<span id="cb3-3"><a href="#cb3-3" aria-hidden="true"></a><span class="co">% The example shows how to initialize the status and progress bars to be used in a </span></span>
<span id="cb3-4"><a href="#cb3-4" aria-hidden="true"></a><span class="co">% for loop. The object passes a message to its container (the dataSource object) </span></span>
<span id="cb3-5"><a href="#cb3-5" aria-hidden="true"></a><span class="co">% and the container ask the gui controller, mobilabApplication object, to update the</span></span>
<span id="cb3-6"><a href="#cb3-6" aria-hidden="true"></a><span class="co">% progress bar.</span></span>
<span id="cb3-7"><a href="#cb3-7" aria-hidden="true"></a><span class="co">% </span></span>
<span id="cb3-8"><a href="#cb3-8" aria-hidden="true"></a><span class="va">obj</span>.<span class="va">initStatusbar</span>( <span class="fl">1</span><span class="op">,</span> <span class="va">obj</span>.<span class="va">numberOfChannels</span><span class="op">,</span><span class="ss">&#39;Filtering...&#39;</span>)</span></code></pre></div>
<p><a href="/Image:mobilab_initStatusbar.png" title="wikilink">Image:mobilab_initStatusbar.png</a></p></td>
</tr>
<tr class="even">
<td><p>statusbar</p></td>
<td><p>Updates progress and status bars in the gui.</p></td>
<td><dl>
<dt></dt>
<dd><strong>value</strong>: value of the progress bar (integer)
</dd>
<dd><strong>mx</strong>: upper bound of the progress bar (integer)
</dd>
<dd><strong>msg</strong>: status (optional) (string)
</dd>
</dl></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb4"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true"></a> </span>
<span id="cb4-2"><a href="#cb4-2" aria-hidden="true"></a><span class="co">% This code is executed from inside the method &#39;filter&#39; of the class &#39;dataStream&#39;.</span></span>
<span id="cb4-3"><a href="#cb4-3" aria-hidden="true"></a><span class="co">% The example shows how to initialize the status and progress bars to be used in a</span></span>
<span id="cb4-4"><a href="#cb4-4" aria-hidden="true"></a><span class="co">% for loop. The object passes a message to its container (the dataSource object) </span></span>
<span id="cb4-5"><a href="#cb4-5" aria-hidden="true"></a><span class="co">% and the container ask the gui controller, mobilabApplication object, to update the</span></span>
<span id="cb4-6"><a href="#cb4-6" aria-hidden="true"></a><span class="co">% progress bar. </span></span>
<span id="cb4-7"><a href="#cb4-7" aria-hidden="true"></a><span class="kw">for</span> <span class="va">channel</span><span class="op">=</span><span class="fl">1</span><span class="op">:</span><span class="va">obj</span>.<span class="va">numberOfChannels</span></span>
<span id="cb4-8"><a href="#cb4-8" aria-hidden="true"></a>   <span class="co">% filter obj.data(:, channel) </span></span>
<span id="cb4-9"><a href="#cb4-9" aria-hidden="true"></a>   <span class="va">obj</span>.<span class="va">statusbar</span>( <span class="va">channel</span> )<span class="op">;</span></span>
<span id="cb4-10"><a href="#cb4-10" aria-hidden="true"></a><span class="kw">end</span></span></code></pre></div>
<p><a href="/Image:mobilab_statusbar.png" title="wikilink">Image:mobilab_statusbar.png</a></p></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)

<center>

[Image:data_ssource_classes.png](/Image:data_ssource_classes.png "wikilink")
**Figure 2**: Data source hierarchy of classes.

</center>




### dataSource

This is an abstract class that serves as a base for classes that
implement interfaces between data acquisition systems or intermediate
data formats and MoBILAB toolbox.

#### Properties

<table>
<thead>
<tr class="header">
<th><p>Property name</p></th>
<th><p>Type</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>sessionUUID</p></td>
<td><p>string</p></td>
<td><p>Universal unique identifier that links all the data sets belonging to the same session. A session is defined as a raw file or collection of files recorded the same day and its derived processed files. To guarantee that files within the same session are traceable, the sessionUUID code is attached at the end of each file name.<br />
Example:</p>
<dl>
<dt></dt>
<dd>dataset_1 : filename_1_sessionUUID.hdr, filename_1_sessionUUID.bin<br />

</dd>
<dd>dataset_2 : filename_2_sessionUUID.hdr, filename_2_sessionUUID.bin<br />

</dd>
<dd>dataset_n : filename_n_sessionUUID.hdr, filename_n_sessionUUID.bin<br />

</dd>
</dl></td>
</tr>
<tr class="even">
<td><p>mobiDataDirectory</p></td>
<td><p>string</p></td>
<td><p>Path to the directory where the collection of files of one session are stored.</p></td>
</tr>
<tr class="odd">
<td><p>item</p></td>
<td><p>cell array</p></td>
<td><p>Cell array (list) of objects (handles), where each object represents one single data set. The objects connect to binary and header files in the mobiDataDirectory and come up to live as functional entities that "know" what to do with the data sets they handle.</p></td>
</tr>
<tr class="even">
<td><p>container</p></td>
<td><p>mobilabApplication</p></td>
<td><p>The term container is used to refer to an object that can perform certain operations on the contained object but not the other way around. In this case, for a dataSource object the container is an object from the class mobilabApplication. The role of mobilabApplication is controlling the GUI, but because GUI needs change rapidly, a different class can be implemented to satisfy the new requirements in the front-end and still serve as container to the dataSource. This is a way of separating GUI programming from the rest of the application that may be more stable.</p></td>
</tr>
</tbody>
</table>

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>dataSource</p></td>
<td><p>Creates a dataSource object. As this is an abstract class it cannot be instantiated on its own. Therefore, this constructor must be call only within a child class constructor.</p></td>
<td><dl>
<dt></dt>
<dd><strong>mobiDataDirectory</strong>: Path to the directory where the collection of files are or will be stored.
</dd>
<dd><strong>sessionUUID</strong>: String specifying the universal unique identifier common to all the files of the same session.
</dd>
<dd><strong>container</strong>: This is usually a mobilabApplication object that connects the GUI with the low-level functions that each item in the data source may implement.
</dd>
</dl></td>
<td><p>dataSource (handle)</p></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a><span class="va">obj</span><span class="op">@</span><span class="va">dataSource</span>( <span class="va">mobiDataDirectory</span><span class="op">,</span> <span class="va">sessionUUID</span><span class="op">,</span> <span class="va">mobilab</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>export2eeglab</p></td>
<td><p>Export an EEG structure combining multiple streams and event markers. This method takes care of aligning and re-sampling objects with different sampling rates. The first argument is a vector with the indices of the objects whose data will be concatenated (by the channel dimension) one after the other to make EEG.data. The second argument is a vector with the indices of the objects whose event markers will be used to populate EEG.event.</p></td>
<td><dl>
<dt></dt>
<dd><strong>indicesData</strong>: Indices of objects whose channels will be concatenated and used to form EEG.data.
</dd>
<dd><strong>indicesMarkers</strong>: Indices of objects whose event markers will be used to populate EEG.event.
</dd>
<dd><strong>container</strong>: This is usually a mobilabApplication object that connects the GUI with the low-level functions that each item in the data source may implement.
</dd>
</dl></td>
<td><p>EEG (EEGLAB structure)</p></td>
<td><div class="sourceCode" id="cb2"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true"></a><span class="co">% index_eeg_object:    index of the object containing EEG data</span></span>
<span id="cb2-2"><a href="#cb2-2" aria-hidden="true"></a><span class="co">% index_marker_object: index of the object containing the event markers</span></span>
<span id="cb2-3"><a href="#cb2-3" aria-hidden="true"></a></span>
<span id="cb2-4"><a href="#cb2-4" aria-hidden="true"></a><span class="va">EEG</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">export2eeglab</span>( <span class="va">index_eeg_object</span><span class="op">,</span> <span class="va">index_marker_object</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)


### dataSourceXDF

This class imports into MoBILAB files recorder by the Lab Streaming
Layer ([LSL](https://code.google.com/p/labstreaminglayer)) library saved
in xdf or xdfz format.

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>dataSourceXDF</p></td>
<td><p>Creates a dataSourceXDF object.</p></td>
<td><dl>
<dt></dt>
<dd><strong>file</strong>: xdf or xdfz file recorded by LSL
</dd>
<dd><strong>mobiDataDirectory</strong>: path to the directory where the collection of files will be stored
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>obj</strong>: dataSource object (handle)
</dd>
</dl></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a> </span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true"></a><span class="co">% file: xdf or xdfz file recorded by LSL</span></span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true"></a><span class="co">% mobiDataDirectory: path to the directory where the</span></span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true"></a><span class="co">%         collection of files are or will be stored.</span></span>
<span id="cb1-5"><a href="#cb1-5" aria-hidden="true"></a><span class="va">obj</span> <span class="op">=</span> <span class="va">dataSourceXDF</span>( <span class="va">file</span><span class="op">,</span>  <span class="va">mobiDataDirectory</span> )<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)


### dataSourceSET

This class imports EEGLAB .set files into MoBILAB. If the .set file
contains an ICA decomposition it creates two objects, one for EEG and
the other one (a child of the former) for the ICA data.

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>dataSourceSET</p></td>
<td><p>Creates a dataSourceSET object.</p></td>
<td><dl>
<dt></dt>
<dd><strong>file</strong>: EEGLAB set file
</dd>
<dd><strong>mobiDataDirectory</strong>: path to the directory where the collection of files will be stored
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>obj</strong>: dataSource object (handle)
</dd>
</dl></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a><span class="co">% file: EEGLAB .set file</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true"></a><span class="co">% mobiDataDirectory: path to the directory where the</span></span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true"></a><span class="co">%       collection of files are or will be stored.</span></span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true"></a><span class="va">obj</span> <span class="op">=</span> <span class="va">dataSourceSET</span>( <span class="va">file</span><span class="op">,</span>  <span class="va">mobiDataDirectory</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)


### dataSourceMoBI

This class reads into MoBILAB the content of a folder containing MoBILAB
files.

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>dataSourceMoBI</p></td>
<td><p>Creates a dataSourceMoBI object.</p></td>
<td><dl>
<dt></dt>
<dd><strong>folder</strong>: folder containing MoBILAB files
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>obj</strong>: dataSource object (handle)
</dd>
</dl></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a><span class="co">% folder: folder containing MoBILAB files </span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true"></a><span class="va">obj</span> <span class="op">=</span> <span class="va">dataSourceMoBI</span>( <span class="va">folder</span> )<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)


### dataSourceDRF

This class imports into MoBILAB files recorder by Datariver saved in drf
format.

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>dataSourceDRF</p></td>
<td><p>Creates a dataSourceDRF object.</p></td>
<td><dl>
<dt></dt>
<dd><strong>file</strong>: drf file recorded by Datariver
</dd>
<dd><strong>mobiDataDirectory</strong>: path to the directory where the collection of files will be stored
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>obj</strong>: dataSource object (handle)
</dd>
</dl></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a><span class="co">% file: drf file recorded by Datariver</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true"></a><span class="co">% mobiDataDirectory: path to the directory where the</span></span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true"></a><span class="co">%        collection of files are or will be stored.</span></span>
<span id="cb1-4"><a href="#cb1-4" aria-hidden="true"></a><span class="va">obj</span> <span class="op">=</span> <span class="va">dataSourceDRF</span>( <span class="va">file</span><span class="op">,</span>  <span class="va">mobiDataDirectory</span> )<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)


<center>

[Image:stream_classes.png](/Image:stream_classes.png "wikilink")
**Figure 3**: Data stream hierarchy of classes.

</center>




### coreStreamObject

The class coreStreamObject serves as base to all stream objects.

#### Properties

| "Property name   | Type              | Description                                                                                                                                                                                                                                                                                                                                                    |
|------------------|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| name             | string            | Name of the object. It usually reflects the operation that has created the object.                                                                                                                                                                                                                                                                             |
| timeStamp        | vector of doubles | Array of numbers containing the time stamps of each sample in seconds.                                                                                                                                                                                                                                                                                         |
| numberOfChannels | integer           | Number of channels.                                                                                                                                                                                                                                                                                                                                            |
| precision        | string            | Data precision.                                                                                                                                                                                                                                                                                                                                                |
| uuid             | string            | Universal unique identifier. Each object has its own uuid.                                                                                                                                                                                                                                                                                                     |
| sessionUUID      | string            | UUID common to all the objects belonging to the same session. A session is defined as a raw file or collection of files recorded the same day and its derived processed objects.                                                                                                                                                                               |
| writable         | logical           | If true the object can be modified and even deleted, otherwise is considered raw data and it cannot be modified.                                                                                                                                                                                                                                               |
| unit             | cell array        | Cell array of strings specifying the unit of each channel.                                                                                                                                                                                                                                                                                                     |
| owner            | struct            | Contact information of the person who has generated/recorded the data set. It has the fields username, email, and organization. Even when supplying this information is optional it is highly recommended to do so. This info will keep other users from modifying a data set created by somebody else, for instance objects can be deleted only by its owner. |
| header           | string            | Pointer to the file containing the metadata, it has the following structure:path + object name + _ uuid _ sessionUUID .hdr                                                                                                                                                                                                                                   |
| binFile          | string            | Pointer to the file containing the data that is going to be memory mapped. It has the following structure:path + object name + _ uuid _ sessionUUID .bin                                                                                                                                                                                                     |
| samplingRate     | double            | Sampling rate in hertz.                                                                                                                                                                                                                                                                                                                                        |
| label            | cell array        | Cell array of strings specifying the label of each channel.                                                                                                                                                                                                                                                                                                    |
| event            | event             | Event object that contain event markers relative to the time base of the object that serves as container.                                                                                                                                                                                                                                                      |
| data             | matrix            | Matrix size number of samples (same as time stamps) by numberOfChannels. Data is a dependent property that access the time series stored in a binary file through a memory mapping file object. This makes possible working with data sets of any size, even if they don't fit in memory.                                                                      |
| artifactMask     | sparse matrix     | Sparse matrix with the same dimensions of "data". Non-zero entries contain a number between 0 and 1 with the probability of the correspondent sample to be an artifact.                                                                                                                                                                                        |
| auxChannel       | structure         | Auxiliary channels whose type may be not the same as the data contained in obj.data. For instance a Trigger channel will go here. auxChannel.data contains the data and auxChannel.label the channel labels.                                                                                                                                                   |
| container        | dataSource        | Pointer to the dataSource object.                                                                                                                                                                                                                                                                                                                              |
| pointer          | coreStreamObject  | Pointer to the parent object. Object containing raw data have no parent, in this case it returns empty.                                                                                                                                                                                                                                                        |
| children         | cell array        | Cell array containing immediate descendant objects.                                                                                                                                                                                                                                                                                                            |
| history          | string            | Command who has created the object. Calling this command will produce exactly the same data set. This field is very useful for the creation of scripts.                                                                                                                                                                                                        |
|                  |                   |                                                                                                                                                                                                                                                                                                                                                                |

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>coreStreamObject</p></td>
<td><p>Creates a coreStreamObject. As this is an abstract class it cannot be instantiated on its own. Therefore, this constructor must be called only from within a child class constructor.</p></td>
<td><dl>
<dt></dt>
<dd><strong>header</strong>: header file (string)
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>obj</strong>: coreStreamObject (handle)
</dd>
</dl></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a><span class="co">% executed from within a derived class constructor</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true"></a><span class="va">obj</span><span class="op">@</span><span class="va">coreStreamObject</span>(<span class="va">header</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>copyobj</p></td>
<td><p>Creates a new object calling the appropriated constructor.</p></td>
<td><dl>
<dt></dt>
<dd><strong>parentCommand</strong>: structure with the following fields: 1) commandName (string), 2) uuid(string), uuid of the parent object, and 3) varargin, cell array of input arguments.
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle tho the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb2"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true"></a><span class="co">% eegObj is raw data it cannot be modified, if you need to</span></span>
<span id="cb2-2"><a href="#cb2-2" aria-hidden="true"></a><span class="co">% modify raw data in your own routines you can make a copy of it</span></span>
<span id="cb2-3"><a href="#cb2-3" aria-hidden="true"></a><span class="va">eegObj</span>  <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb2-4"><a href="#cb2-4" aria-hidden="true"></a><span class="va">eegObj2</span> <span class="op">=</span> <span class="va">copyobj</span>( <span class="va">eegObj</span> )<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>inspect</p></td>
<td><p>Pops up a figure showing all the published properties of the object.</p></td>
<td><p>None</p></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb3"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true"></a><span class="co">% eegItem: index of some object containing EEG data</span></span>
<span id="cb3-2"><a href="#cb3-2" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb3-3"><a href="#cb3-3" aria-hidden="true"></a><span class="va">eegObj</span>.<span class="va">inspect</span><span class="op">;</span></span>
<span id="cb3-4"><a href="#cb3-4" aria-hidden="true"></a><span class="co">% observe that the following syntax is also valid</span></span>
<span id="cb3-5"><a href="#cb3-5" aria-hidden="true"></a><span class="va">inspect</span>( <span class="va">eegObj</span> )<span class="op">;</span></span></code></pre></div>
<p>The code above will produce a figure that look like this:<br />
<a href="/File:inspect.png" title="wikilink"><a href="File:inspect.png">File:inspect.png</a></a></p></td>
</tr>
<tr class="even">
<td><p>segmenting</p></td>
<td><p>Creates a new object containing only the data contained in the specified segments. Between every two segments a boundary event is inserted.</p></td>
<td><dl>
<dt></dt>
<dd><strong>startEventMarkers</strong>: string or cell array of strings with the event marker signalizing the start of the segment
</dd>
<dd><strong>endEventMarkers</strong>: string or cell array of strings with the event markers signalizing the end of the segment
</dd>
<dd><strong>segmentName</strong>: string to be added to the name of the new object (optional), default "seg"
</dd>
<dd><strong>channels</strong>: indices of the channels to include in the segmented object, default: all
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>segObj</strong>: segmented object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb4"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true"></a><span class="co">% eegItem: index of some object containing EEG data</span></span>
<span id="cb4-2"><a href="#cb4-2" aria-hidden="true"></a><span class="co">% event marker &#39;701&#39; -&gt; Go</span></span>
<span id="cb4-3"><a href="#cb4-3" aria-hidden="true"></a><span class="co">% event marker &#39;702&#39; -&gt; Stop</span></span>
<span id="cb4-4"><a href="#cb4-4" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb4-5"><a href="#cb4-5" aria-hidden="true"></a><span class="va">segObj</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">segmenting</span>({<span class="ss">&#39;701&#39;</span>}<span class="op">,</span>{<span class="ss">&#39;702&#39;</span>}<span class="op">,</span> <span class="ss">&#39;walking&#39;</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>serialize</p></td>
<td><p>Returns a serialized version of the object in a form of a JSON string.</p></td>
<td><p>None</p></td>
<td><p>JSON string</p></td>
<td><div class="sourceCode" id="cb5"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true"></a> <span class="va">obj</span>.<span class="va">serialize</span> </span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>size</p></td>
<td><p>Returns the two-element row vector containing the number of rows and columns in obj.data, where prod(size(obj.data)) is equal to length(obj.timeStamp) * obj.numberOfChannels. In case of reshaping the data size will return a vector with many elements as new dimensions.</p></td>
<td><dl>
<dt></dt>
<dd><strong>dim</strong>: dimension, make size returns the length of the specified dimension
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>dimVector</strong>: vector with the length of each dimension of the data
</dd>
</dl></td>
<td><div class="sourceCode" id="cb6"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb6-2"><a href="#cb6-2" aria-hidden="true"></a><span class="va">dim</span>    <span class="op">=</span> <span class="va">size</span>( <span class="va">eegObj</span> )<span class="op">;</span>   <span class="co">% number of time points , number of channels</span></span>
<span id="cb6-3"><a href="#cb6-3" aria-hidden="true"></a><span class="va">dim</span>    <span class="op">=</span> <span class="va">size</span>( <span class="va">eegObj</span><span class="op">,</span> <span class="fl">1</span>)<span class="op">;</span> <span class="co">% number of time points</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>reshape</p></td>
<td><p>Reshape obj.data.</p></td>
<td><dl>
<dt></dt>
<dd><strong>dim</strong>: vector with the length of each new dimension
</dd>
</dl></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb7"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true"></a><span class="co">% mocapItem: index of some object containing mocap data</span></span>
<span id="cb7-2"><a href="#cb7-2" aria-hidden="true"></a><span class="va">mocapObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">mocapItem</span> }<span class="op">;</span></span>
<span id="cb7-3"><a href="#cb7-3" aria-hidden="true"></a><span class="va">dim</span>      <span class="op">=</span> <span class="va">size</span>( <span class="va">mocapObj</span> )<span class="op">;</span></span>
<span id="cb7-4"><a href="#cb7-4" aria-hidden="true"></a><span class="va">reshape</span>( <span class="va">mocapObj</span><span class="op">,</span> [<span class="va">dim</span>(<span class="fl">1</span>)<span class="op">,</span> <span class="fl">3</span> <span class="va">dim</span>(<span class="fl">2</span>)<span class="op">/</span><span class="fl">3</span>])<span class="op">;</span></span>
<span id="cb7-5"><a href="#cb7-5" aria-hidden="true"></a><span class="va">figure</span><span class="op">;</span></span>
<span id="cb7-6"><a href="#cb7-6" aria-hidden="true"></a><span class="va">plot</span>( <span class="va">mocapObj</span>.<span class="va">timeStamp</span><span class="op">,</span> <span class="va">mocapObj</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span><span class="op">,</span><span class="fl">1</span>))<span class="op">;</span></span>
<span id="cb7-7"><a href="#cb7-7" aria-hidden="true"></a><span class="va">xlabel</span>(<span class="ss">&#39;Time (sec)&#39;</span>)<span class="op">;</span></span>
<span id="cb7-8"><a href="#cb7-8" aria-hidden="true"></a><span class="va">title</span>(<span class="ss">&#39;X-coordinate of Marker 1&#39;</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>getTimeIndex</p></td>
<td><p>Returns the indices correspondent to the input vector of time stamps.</p></td>
<td><dl>
<dt></dt>
<dd><strong>latencyInSeconds</strong>: vector of time stamps in seconds
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>latencyInSamples</strong>: latency in samples.
</dd>
</dl></td>
<td><div class="sourceCode" id="cb8"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true"></a><span class="va">eegObj</span>           <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb8-2"><a href="#cb8-2" aria-hidden="true"></a><span class="va">latencyInSeconds</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">timeStamp</span>( <span class="fl">1</span><span class="op">:</span> <span class="va">eegObj</span>.<span class="va">samplingRate</span> )<span class="op">;</span></span>
<span id="cb8-3"><a href="#cb8-3" aria-hidden="true"></a><span class="va">latencyInSamples</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">getTimeIndex</span>( <span class="va">latencyInSeconds</span> )<span class="op">;</span></span>
<span id="cb8-4"><a href="#cb8-4" aria-hidden="true"></a><span class="va">samples</span>          <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">data</span>( <span class="va">latencyInSamples</span><span class="op">,</span> <span class="op">:</span>)<span class="op">;</span></span>
<span id="cb8-5"><a href="#cb8-5" aria-hidden="true"></a><span class="va">figure</span><span class="op">;</span><span class="va">plot</span>(<span class="va">latencyInSeconds</span><span class="op">,</span> <span class="va">saamples</span>)<span class="op">;</span></span>
<span id="cb8-6"><a href="#cb8-6" aria-hidden="true"></a><span class="va">xlabel</span>(<span class="ss">&#39;Time (sec)&#39;</span>)<span class="op">;</span></span>
<span id="cb8-7"><a href="#cb8-7" aria-hidden="true"></a><span class="va">title</span>(<span class="ss">&#39;First second of data&#39;</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>isMemoryMappingActive</p></td>
<td><p>Returns true if the connection with the binary file is valid, otherwise returns false.</p></td>
<td><p>None</p></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb9"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true"></a> <span class="kw">if</span> <span class="va">isMemoryMappingActive</span>(<span class="va">obj</span>)<span class="op">,</span> <span class="va">disp</span>(<span class="ss">&#39;It is active.&#39;</span>)<span class="op">;</span><span class="kw">end</span> </span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>divideStreamObject</p></td>
<td><p>Creates a new object from a subset of channels in the parent object.</p></td>
<td><dl>
<dt></dt>
<dd><strong>channels</strong> : channels to keep
</dd>
<dd><strong>labels</strong> : labels of the channels in the new object, if passed empty uses the labels in the parent object that correspond to the selected channels
</dd>
<dd><strong>name</strong>: name of the new object, default: 'subSet_' + obj.name
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb10"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true"></a><span class="co">% Suppose we have used an EEG device with 128 channels, where the two groups</span></span>
<span id="cb10-2"><a href="#cb10-2" aria-hidden="true"></a><span class="co">% of consecutive 64 channels correspond to participants 1 and 2. This example</span></span>
<span id="cb10-3"><a href="#cb10-3" aria-hidden="true"></a><span class="co">% separates the data in one object per subject.</span></span>
<span id="cb10-4"><a href="#cb10-4" aria-hidden="true"></a></span>
<span id="cb10-5"><a href="#cb10-5" aria-hidden="true"></a><span class="va">eegObj</span>       <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span> <span class="co">% data subject 1 and 2</span></span>
<span id="cb10-6"><a href="#cb10-6" aria-hidden="true"></a><span class="va">channels_1</span>   <span class="op">=</span> [<span class="fl">1</span><span class="op">:</span><span class="fl">64</span>]<span class="op">;</span>      <span class="co">% channels subject 1</span></span>
<span id="cb10-7"><a href="#cb10-7" aria-hidden="true"></a><span class="va">channels_2</span>   <span class="op">=</span> [<span class="fl">65</span><span class="op">:</span><span class="fl">128</span>]<span class="op">;</span>    <span class="co">% channels subject 2</span></span>
<span id="cb10-8"><a href="#cb10-8" aria-hidden="true"></a><span class="va">labels_1</span>     <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">label</span>( <span class="va">channels_1</span> )<span class="op">;</span></span>
<span id="cb10-9"><a href="#cb10-9" aria-hidden="true"></a><span class="va">labels_2</span>     <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">label</span>( <span class="va">channels_2</span> )<span class="op">;</span></span>
<span id="cb10-10"><a href="#cb10-10" aria-hidden="true"></a><span class="va">objectName_1</span> <span class="op">=</span> [<span class="va">eegObj</span>.<span class="va">name</span> <span class="ss">&#39;_1&#39;</span>]<span class="op">;</span></span>
<span id="cb10-11"><a href="#cb10-11" aria-hidden="true"></a><span class="va">objectName_2</span> <span class="op">=</span> [<span class="va">eegObj</span>.<span class="va">name</span> <span class="ss">&#39;_2&#39;</span>]<span class="op">;</span></span>
<span id="cb10-12"><a href="#cb10-12" aria-hidden="true"></a><span class="va">eegObj_1</span>     <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">divideStreamObject</span>( <span class="va">channels_1</span><span class="op">,</span> <span class="va">labels_1</span><span class="op">,</span> <span class="va">objectName_1</span>)<span class="op">;</span></span>
<span id="cb10-13"><a href="#cb10-13" aria-hidden="true"></a><span class="va">eegObj_2</span>     <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">divideStreamObject</span>( <span class="va">channels_2</span><span class="op">,</span> <span class="va">labels_2</span><span class="op">,</span> <span class="va">objectName_2</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>dataStreamBrowser</p></td>
<td><p>Pops up a time series browser.</p></td>
<td><p>None</p></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb11"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb11-1"><a href="#cb11-1" aria-hidden="true"></a> </span>
<span id="cb11-2"><a href="#cb11-2" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb11-3"><a href="#cb11-3" aria-hidden="true"></a><span class="va">eegObj</span>.<span class="va">dataStreamBrowser</span><span class="op">;</span></span></code></pre></div>
<p>The code above will produce a figure that look like this:<br />
<a href="/File:dataStreamBrowser.png" title="wikilink"><a href="File:dataStreamBrowser.png">File:dataStreamBrowser.png</a></a></p></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)


### dataStream

This class serves as base class to all objects that representing some
modality of time series data. It defines methods for re-sampling,
smoothing, filtering, plotting, fft, and time frequency analysis.

#### Methods

<table>
<thead>
<tr class="header">
<th><p>Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>dataStream</p></td>
<td><p>Creates a dataStream object.</p></td>
<td><dl>
<dt></dt>
<dd><strong>header</strong>: header file (string)
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>obj</strong>: dataStream object (handle)
</dd>
</dl></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a> <span class="va">obj</span> <span class="op">=</span> <span class="va">dataStream</span>(<span class="va">header</span>)<span class="op">;</span> </span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>plot</p></td>
<td><p>Plots the time series in a browser window using the method dataStreamBrowser.</p></td>
<td><p>None</p></td>
<td><dl>
<dt></dt>
<dd><strong>hBrowser</strong>: handle to the browser
</dd>
</dl></td>
<td><div class="sourceCode" id="cb2"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb2-2"><a href="#cb2-2" aria-hidden="true"></a><span class="va">plot</span>( <span class="va">eegObj</span>)<span class="op">;</span></span>
<span id="cb2-3"><a href="#cb2-3" aria-hidden="true"></a><span class="co">% hBrowser = plot( eegObj); </span></span></code></pre></div>
<p><br />
The code above will produce a figure that look like this:<br />
<a href="/File:dataStreamBrowser.png" title="wikilink"><a href="File:dataStreamBrowser.png">File:dataStreamBrowser.png</a></a></p></td>
</tr>
<tr class="odd">
<td><p>sgolayFilter</p></td>
<td><p>Implements and applies a Savitzky-Golay filter. Savitzky-Golay smoothing filters (also called digital smoothing polynomial filters or least-squares smoothing filters) are typically used to "smooth out" a noisy signal whose frequency span (without noise) is large. In this type of application, Savitzky-Golay smoothing filters perform much better than standard averaging FIR filters, which tend to filter out a significant portion of the signal's high frequency content along with the noise. Although Savitzky-Golay filters are more effective at preserving the pertinent high frequency components of the signal, they are less successful than standard averaging FIR filters at rejecting noise. Savitzky-Golay filters are optimal in the sense that they minimize the least-squares error in fitting a polynomial to frames of noisy data.</p></td>
<td><dl>
<dt></dt>
<dd><strong>order</strong>: order of the polynomial
</dd>
<dd><strong>movingWindow</strong>: number of samples used in the least-square fitting of the polinomial. The size of the window must be odd, if order = movinWindow - 1. the filter produce no smoothing.
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb3"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true"></a><span class="va">order</span> <span class="op">=</span> <span class="fl">4</span><span class="op">;</span></span>
<span id="cb3-2"><a href="#cb3-2" aria-hidden="true"></a><span class="va">movingWindow</span> <span class="op">=</span> <span class="fl">33</span><span class="op">;</span></span>
<span id="cb3-3"><a href="#cb3-3" aria-hidden="true"></a><span class="va">obj</span>  <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">itemIndex</span> }<span class="op">;</span></span>
<span id="cb3-4"><a href="#cb3-4" aria-hidden="true"></a><span class="va">cobj</span> <span class="op">=</span> <span class="va">obj</span>.<span class="va">sgolayFilter</span>( <span class="va">order</span><span class="op">,</span> <span class="va">movinWindow</span> )<span class="op">;</span></span>
<span id="cb3-5"><a href="#cb3-5" aria-hidden="true"></a><span class="va">figure</span><span class="op">;</span><span class="va">plot</span>( <span class="va">obj</span>.<span class="va">timeStamp</span><span class="op">,</span> [<span class="va">obj</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>) <span class="va">cobj</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>)] )<span class="op">;</span></span>
<span id="cb3-6"><a href="#cb3-6" aria-hidden="true"></a><span class="va">xlabel</span>(<span class="ss">&#39;Time (sec)&#39;</span>)<span class="op">;</span></span>
<span id="cb3-7"><a href="#cb3-7" aria-hidden="true"></a><span class="va">legend</span>({<span class="va">obj</span>.<span class="va">name</span> <span class="va">cobj</span>.<span class="va">name</span>})<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>smooth</p></td>
<td><p>Smooth the data.</p></td>
<td><dl>
<dt></dt>
<dd><strong>movingWindow</strong>: length of the smoothing window (integer), default: 16
</dd>
<dd><strong>method</strong>: method of smoothing, can be moving, lowess, loess, sgolay, rlowess, rloess; default: moving
</dd>
<dd><strong>channels</strong>: channels to smooth, default: all
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb4"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true"></a><span class="va">movingWindow</span> <span class="op">=</span> <span class="fl">32</span><span class="op">;</span></span>
<span id="cb4-2"><a href="#cb4-2" aria-hidden="true"></a><span class="va">method</span>       <span class="op">=</span> <span class="ss">&#39;moving&#39;</span><span class="op">;</span></span>
<span id="cb4-3"><a href="#cb4-3" aria-hidden="true"></a><span class="va">obj</span>          <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">itemIndex</span> }<span class="op">;</span></span>
<span id="cb4-4"><a href="#cb4-4" aria-hidden="true"></a><span class="va">cobj</span>         <span class="op">=</span> <span class="va">obj</span>.<span class="va">smooth</span>( <span class="va">movingWindow</span><span class="op">,</span> <span class="va">method</span> )<span class="op">;</span></span>
<span id="cb4-5"><a href="#cb4-5" aria-hidden="true"></a><span class="va">figure</span><span class="op">;</span><span class="va">plot</span>( <span class="va">obj</span>.<span class="va">timeStamp</span><span class="op">,</span> [<span class="va">obj</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>) <span class="va">cobj</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>)] )<span class="op">;</span></span>
<span id="cb4-6"><a href="#cb4-6" aria-hidden="true"></a><span class="va">xlabel</span>(<span class="ss">&#39;Time (sec)&#39;</span>)<span class="op">;</span></span>
<span id="cb4-7"><a href="#cb4-7" aria-hidden="true"></a><span class="va">legend</span>({<span class="va">obj</span>.<span class="va">name</span> <span class="va">cobj</span>.<span class="va">name</span>})<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>firDesign</p></td>
<td><p>Designs a windowed linear-phase FIR filter using a Hann (Hanning) window. It calls internally the function fir1.</p></td>
<td><dl>
<dt></dt>
<dd><strong>filterOrder</strong>: integer representing the order of the filter
</dd>
<dd><strong>filterType</strong>: could be: 1) 'lowpass', 2) highpass, 3) 'bandpass', or 4) 'stopband'
</dd>
<dd><strong>cutoff</strong>: vector of cutoff frequencies (in Hz)
</dd>
<dd><strong>plotFlag</strong>: logical that if true plots the frequency response of the filter
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>b</strong>: coefficients of the filter
</dd>
</dl></td>
<td><div class="sourceCode" id="cb5"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb5-2"><a href="#cb5-2" aria-hidden="true"></a><span class="va">filterOrder</span> <span class="op">=</span> <span class="va">round</span>(<span class="va">eegObj</span>.<span class="va">samplingRate</span><span class="op">*</span><span class="fl">1.25</span>)<span class="op">;</span></span>
<span id="cb5-3"><a href="#cb5-3" aria-hidden="true"></a><span class="va">cutoff</span> <span class="op">=</span> [<span class="fl">1</span> <span class="fl">128</span>]<span class="op">;</span> <span class="co">% assuming the sampling rate is &gt; 256 Hz</span></span>
<span id="cb5-4"><a href="#cb5-4" aria-hidden="true"></a><span class="va">b</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">firDesign</span>( <span class="va">filterOrder</span><span class="op">,</span> <span class="ss">&#39;bandpass&#39;</span><span class="op">,</span> <span class="va">cutoff</span><span class="op">,</span> <span class="va">true</span>)<span class="op">;</span></span></code></pre></div>
<p>This code will produce the following figure:<br />
<a href="/File:firDesign.png" title="wikilink"><a href="File:firDesign.png">File:firDesign.png</a></a></p></td>
</tr>
<tr class="even">
<td><p>filter</p></td>
<td><p>Design/applies or applies a zero-lag FIR filter.</p></td>
<td><p>Variant 1:</p>
<dl>
<dt></dt>
<dd><strong>filterType</strong>: can be: 1) lowpass, 2) bandpass, 3) highpass, or 4) bandstop
</dd>
<dd><strong>cutoff</strong>: vector of cutoff frequencies (in Hz)
</dd>
<dd><strong>channels</strong>: channels to filter, default: all
</dd>
<dd><strong>order</strong>: order of the filter, default: 1024
</dd>
<dd><strong>plotFreqz</strong>: if true plots the frequency response of the filter
</dd>
</dl>
<p><br />
Variant 2</p>
<dl>
<dt></dt>
<dd><strong>b</strong>: filter's numerator's coefficients
</dd>
<dd><strong>a</strong>: filter's denominator's coefficients
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb6"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb6-2"><a href="#cb6-2" aria-hidden="true"></a><span class="co">%</span></span>
<span id="cb6-3"><a href="#cb6-3" aria-hidden="true"></a><span class="co">% Variant 1:</span></span>
<span id="cb6-4"><a href="#cb6-4" aria-hidden="true"></a><span class="va">eegObjFilt1</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">filter</span>( <span class="ss">&#39;bandpass&#39;</span><span class="op">,</span> [<span class="fl">1</span> <span class="fl">45</span>] )<span class="op">;</span></span>
<span id="cb6-5"><a href="#cb6-5" aria-hidden="true"></a><span class="co">%</span></span>
<span id="cb6-6"><a href="#cb6-6" aria-hidden="true"></a><span class="co">% Variant 2:</span></span>
<span id="cb6-7"><a href="#cb6-7" aria-hidden="true"></a><span class="co">% compute the coefficient of the filter by other method</span></span>
<span id="cb6-8"><a href="#cb6-8" aria-hidden="true"></a><span class="va">b</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">firDesign</span>( <span class="fl">640</span><span class="op">,</span> <span class="ss">&#39;bandpass&#39;</span><span class="op">,</span> [<span class="fl">1</span> <span class="fl">45</span>] )<span class="op">;</span></span>
<span id="cb6-9"><a href="#cb6-9" aria-hidden="true"></a><span class="va">eegObjFilt2</span>  <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">filter</span>( <span class="va">b</span><span class="op">,</span> <span class="fl">1</span> )<span class="op">;</span></span>
<span id="cb6-10"><a href="#cb6-10" aria-hidden="true"></a><span class="va">figure</span><span class="op">;</span><span class="va">plot</span>( <span class="va">eegObj</span>.<span class="va">timeStamp</span><span class="op">,</span> [<span class="va">eegObj</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>) <span class="va">eegObjFilt1</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>)] )<span class="op">;</span></span>
<span id="cb6-11"><a href="#cb6-11" aria-hidden="true"></a><span class="va">xlabel</span>(<span class="ss">&#39;Time (sec)&#39;</span>)<span class="op">;</span> <span class="va">legend</span>({<span class="va">eegObj</span>.<span class="va">name</span> <span class="va">eegObjFilt1</span>.<span class="va">name</span>})<span class="op">;</span></span>
<span id="cb6-12"><a href="#cb6-12" aria-hidden="true"></a><span class="va">figure</span><span class="op">;</span><span class="va">plot</span>( <span class="va">eegObj</span>.<span class="va">timeStamp</span><span class="op">,</span> <span class="va">eegObjFilt1</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>)<span class="op">-</span><span class="va">eegObjFilt2</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>) )<span class="op">;</span></span>
<span id="cb6-13"><a href="#cb6-13" aria-hidden="true"></a><span class="va">xlabel</span>(<span class="ss">&#39;Time (sec)&#39;</span>)<span class="op">;</span><span class="va">ylabel</span>(<span class="ss">&#39;Variant1 - Variant2&#39;</span>)</span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>resample</p></td>
<td><p>Re-sample the time series. This method is implemented in two steps: 1) interpolation to match the new sampling rate and 2) in case of downsample it goes on to lowpass the signal to eliminate possible aliasing. You can change the sampling rate of the time series simply by changing obj.samplingRate. The set method of this property will call resample to do the job.</p></td>
<td><dl>
<dt></dt>
<dd><strong>newSamplingRate</strong>: neew sampling rate
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb7"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb7-2"><a href="#cb7-2" aria-hidden="true"></a>       </span>
<span id="cb7-3"><a href="#cb7-3" aria-hidden="true"></a><span class="co">% downsampling</span></span>
<span id="cb7-4"><a href="#cb7-4" aria-hidden="true"></a><span class="va">eegObj1</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">resample</span>( <span class="va">eegObj</span>.<span class="va">samplingRate</span><span class="op">/</span><span class="fl">2</span> )<span class="op">;</span></span>
<span id="cb7-5"><a href="#cb7-5" aria-hidden="true"></a></span>
<span id="cb7-6"><a href="#cb7-6" aria-hidden="true"></a><span class="co">% upsampling</span></span>
<span id="cb7-7"><a href="#cb7-7" aria-hidden="true"></a><span class="va">eegObj2</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">resample</span>( <span class="va">eegObj</span>.<span class="va">samplingRate</span><span class="op">*</span><span class="fl">2</span> )<span class="op">;</span></span>
<span id="cb7-8"><a href="#cb7-8" aria-hidden="true"></a></span>
<span id="cb7-9"><a href="#cb7-9" aria-hidden="true"></a><span class="va">figure</span><span class="op">;</span> <span class="va">hold</span> <span class="va">on</span><span class="op">;</span> <span class="va">grid</span> <span class="va">on</span><span class="op">;</span></span>
<span id="cb7-10"><a href="#cb7-10" aria-hidden="true"></a><span class="va">plot</span>( <span class="va">eegObj</span>.<span class="va">timeStamp</span><span class="op">,</span> <span class="va">eegObj</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>))<span class="op">;</span></span>
<span id="cb7-11"><a href="#cb7-11" aria-hidden="true"></a><span class="va">plot</span>(<span class="va">eegObj1</span>.<span class="va">timeStamp</span><span class="op">,</span> <span class="va">eegObj1</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>)<span class="op">,</span> <span class="ss">&#39;g&#39;</span>)<span class="op">;</span></span>
<span id="cb7-12"><a href="#cb7-12" aria-hidden="true"></a><span class="va">plot</span>(<span class="va">eegObj2</span>.<span class="va">timeStamp</span><span class="op">,</span> <span class="va">eegObj2</span>.<span class="va">data</span>(<span class="op">:,</span><span class="fl">1</span>)<span class="op">,</span> <span class="ss">&#39;r&#39;</span>)<span class="op">;</span></span>
<span id="cb7-13"><a href="#cb7-13" aria-hidden="true"></a><span class="va">xlabel</span>(<span class="ss">&#39;Time (sec)&#39;</span>)<span class="op">;</span> <span class="va">legend</span>({<span class="va">eegObj</span>.<span class="va">name</span><span class="op">,</span> <span class="ss">&#39;donwsampled&#39;</span> <span class="ss">&#39;upsampled&#39;</span>})<span class="op">;</span></span>
<span id="cb7-14"><a href="#cb7-14" aria-hidden="true"></a><span class="co">% without creating new objects you can simply run this:</span></span>
<span id="cb7-15"><a href="#cb7-15" aria-hidden="true"></a><span class="co">% eegObj.samplingRate = eegObj.samplingRate/2; % downsample </span></span>
<span id="cb7-16"><a href="#cb7-16" aria-hidden="true"></a><span class="co">% eegObj.samplingRate = eegObj.samplingRate*2; % upsample back to the original sampling rate</span></span></code></pre></div>
<p>This code should produce something like this:<br />
<a href="/File:resample.png" title="wikilink"><a href="File:resample.png">File:resample.png</a></a></p></td>
</tr>
<tr class="even">
<td><p>ica</p></td>
<td><p>Performs the Independent Component Analysis of the time series. If a NVIDIA GPU card is available it uses cudaica (20x faster), otherwise uses binica. In both cases the InfoMax criteria is implemented. The method takes care of rank deficient data.</p></td>
<td><dl>
<dt></dt>
<dd><strong>channels</strong>: channels to do ica on, default: all
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb8"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true"></a><span class="va">eegObj</span>   <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb8-2"><a href="#cb8-2" aria-hidden="true"></a><span class="va">channels</span> <span class="op">=</span> <span class="fl">1</span><span class="op">:</span><span class="va">eegObj</span>.<span class="va">numberOfChannels</span><span class="op">;</span></span>
<span id="cb8-3"><a href="#cb8-3" aria-hidden="true"></a><span class="va">icaObj</span>   <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">ica</span>( <span class="va">channels</span> )<span class="op">;</span></span>
<span id="cb8-4"><a href="#cb8-4" aria-hidden="true"></a><span class="va">plot</span>(<span class="va">icaObj</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td><p>spectrum</p></td>
<td><p>Computes the power spectral density (psd).</p></td>
<td><dl>
<dt></dt>
<dd><strong>method</strong>: can be mtm (Thomson multitaper method), welch, periodogram, or yulear (Yule-Walker's method)
</dd>
<dd><strong>channels</strong>: channels to compute the psd on, default: all
</dd>
<dd><strong>plotFlag</strong>: if true plots the psd, default: true
</dd>
<dd><strong>plotType</strong>: 2 or 3D plot, default: 2D
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>psdData</strong>: power spectral density (matrix)
</dd>
<dd><strong>frequency</strong>: frequency axis (hertz)
</dd>
</dl></td>
<td><div class="sourceCode" id="cb9"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true"></a><span class="va">eegObj</span>   <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb9-2"><a href="#cb9-2" aria-hidden="true"></a><span class="va">method</span>   <span class="op">=</span> <span class="ss">&#39;welch&#39;</span><span class="op">;</span> </span>
<span id="cb9-3"><a href="#cb9-3" aria-hidden="true"></a><span class="va">channels</span> <span class="op">=</span> <span class="fl">1</span><span class="op">:</span><span class="fl">10</span><span class="op">;</span></span>
<span id="cb9-4"><a href="#cb9-4" aria-hidden="true"></a><span class="va">plotFlag</span> <span class="op">=</span> <span class="va">true</span><span class="op">;</span></span>
<span id="cb9-5"><a href="#cb9-5" aria-hidden="true"></a>[<span class="va">psdData</span><span class="op">,</span><span class="va">frequency</span>] <span class="op">=</span> <span class="va">spectrum</span>( <span class="va">eegObj</span><span class="op">,</span> <span class="va">method</span><span class="op">,</span> <span class="va">channels</span><span class="op">,</span> <span class="va">plotFlag</span>)<span class="op">;</span></span></code></pre></div>
<p>The PSD of EEG data could look like this:<br />
<a href="/File:welch.png" title="wikilink"><a href="File:welch.png">File:welch.png</a></a><br />
Observe that this an EEG that has been bandpassed between 1 and 128 Hz, it contains line noise (the peak at 60 Hz) and possible leaks from EMG, eye movements, etc.</p></td>
</tr>
<tr class="even">
<td><p>continuousWaveletTransform</p></td>
<td><p>Computes the time-frequency representation of the time series using the Continuous Wavelet Transform.</p></td>
<td><dl>
<dt></dt>
<dd><strong>channels</strong>: channels to compute the time frequecy decomposition of, default: all
</dd>
<dd><strong>wavelet</strong>: name of the wavelet, could be: cmor1-1.5, morl, morlex, morl0, mexh, or paul
</dd>
<dd><strong>fmin</strong>: minimum frequency in the frequency axis, default: 2 Hz
</dd>
<dd><strong>fmax</strong>: maximum frequency in the frequency axis, default: obj.samplingRate/2
</dd>
<dd><strong>numFreq</strong>: number of frequencies, default: 64
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb10"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb10-1"><a href="#cb10-1" aria-hidden="true"></a><span class="va">eegObj</span>   <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb10-2"><a href="#cb10-2" aria-hidden="true"></a><span class="va">channels</span> <span class="op">=</span> <span class="fl">1</span><span class="op">:</span><span class="va">eegObj</span>.<span class="va">numberOfChannels</span><span class="op">;</span></span>
<span id="cb10-3"><a href="#cb10-3" aria-hidden="true"></a><span class="va">wavelet</span>  <span class="op">=</span> <span class="ss">&#39;cmor1-1.5&#39;</span><span class="op">;</span></span>
<span id="cb10-4"><a href="#cb10-4" aria-hidden="true"></a><span class="va">fmin</span>     <span class="op">=</span> <span class="fl">2</span><span class="op">;</span></span>
<span id="cb10-5"><a href="#cb10-5" aria-hidden="true"></a><span class="va">fmax</span>     <span class="op">=</span> <span class="fl">45</span><span class="op">;</span></span>
<span id="cb10-6"><a href="#cb10-6" aria-hidden="true"></a><span class="va">numFreq</span>  <span class="op">=</span> <span class="fl">64</span><span class="op">;</span></span>
<span id="cb10-7"><a href="#cb10-7" aria-hidden="true"></a><span class="va">tfObj</span>    <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">continuousWaveletTransform</span>( <span class="va">channels</span><span class="op">,</span> <span class="va">wavelet</span><span class="op">,</span> <span class="va">fmin</span><span class="op">,</span> <span class="va">fmax</span><span class="op">,</span> <span class="va">numFreq</span>)<span class="op">;</span></span>
<span id="cb10-8"><a href="#cb10-8" aria-hidden="true"></a><span class="va">plot</span>( <span class="va">tfObj</span> )<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)


### eeg

The class eeg defines analysis methods exclusively for EEG data. It
inherits signal processing methods from
[dataStream](http://sccn.ucsd.edu/wiki/Mobilab_software#dataStream) and
incorporates routines for custom artifact rejection, filtering, and
source localization. It also inherits from headModel fields and methods
for co-registration of head shape and sensor coordinates, anatomic
labeling of the cortical surface, and fast computation of the lead field
matrix of realistic geometries by means of
[OpenMEEG](http://www-sop.inria.fr/athena/software/OpenMEEG/index.php?page=home).

#### Properties

<table>
<thead>
<tr class="header">
<th><p>Property name</p></th>
<th><p>Type</p></th>
<th><p>Description</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>channelSpace</p></td>
<td><p>number of sensors by 3 matrix</p></td>
<td><p>xyz coordinates of the sensors. Inherited from <a href="http://sccn.ucsd.edu/wiki/MoBILAB/headModel">headModel</a>.</p></td>
</tr>
<tr class="even">
<td><p>fiducials</p></td>
<td><p>structure</p></td>
<td><p>xyz of the fiducial landmarks: nassion, lpa, rpa, vertex, and inion. Inherited from <a href="http://sccn.ucsd.edu/wiki/MoBILAB/headModel">headModel</a>.</p></td>
</tr>
<tr class="odd">
<td><p>surfaces</p></td>
<td><p>string</p></td>
<td><p>Pointer to the file where the surfaces representing different layers of tissue are stored. The surfaces<br />
must be in an array of MATLAB patches in the following order: 1) scalp, 2) skull, 3) brain (gray matter<br />
or average between gray and white matter). Inherited from <a href="http://sccn.ucsd.edu/wiki/MoBILAB/headModel">headModel</a>.</p></td>
</tr>
<tr class="even">
<td><p>atlas</p></td>
<td><p>structure</p></td>
<td><p>Atlas correspondent to the most internal of the surfaces (gray matter). Inherited from <a href="http://sccn.ucsd.edu/wiki/MoBILAB/headModel">headModel</a>.</p></td>
</tr>
<tr class="odd">
<td><p>leadFieldFile</p></td>
<td><p>string</p></td>
<td><p>Pointer to the file where the lead field matrix was stored. Inherited from <a href="http://sccn.ucsd.edu/wiki/MoBILAB/headModel">headModel</a>.</p></td>
</tr>
<tr class="even">
<td><p>isReferenced</p></td>
<td><p>logical</p></td>
<td><p>It reflects whether an EEG data set has been re-referenced of not.</p></td>
</tr>
<tr class="odd">
<td><p>reference</p></td>
<td><p>cell array</p></td>
<td><p>Labels of the channels used to compute the reference.</p></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

#### Methods

<table>
<thead>
<tr class="header">
<th><p>style="width: 15%; | Method name</p></th>
<th><p>Description</p></th>
<th><p>Input arguments</p></th>
<th><p>Output arguments</p></th>
<th><p>Usage</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>readMontage</p></td>
<td><p>Reads a file containing the sensor positions and its labels. If recorder, it also extracts fiducial landmarks. If the number of channels in the file are less than the number of channels in the object, a new object is created with the common set. If more than one file is supplied the program creates separate objects containing the different set of channels selected by each file.</p></td>
<td><dl>
<dt></dt>
<dd><strong>file</strong>: filename. The following formats are supported: BESA or EGI3D cartesian .sfp, Polhemus .elp, Matlab .xyz or .sph, EEGLAB .loc, and Neuroscan .asc or .dat.
</dd>
</dl></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb1"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb1-1"><a href="#cb1-1" aria-hidden="true"></a><span class="va">eegObj</span>  <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb1-2"><a href="#cb1-2" aria-hidden="true"></a><span class="va">file</span> <span class="op">=</span> <span class="ss">&#39;sensor_positions.sfp&#39;</span></span>
<span id="cb1-3"><a href="#cb1-3" aria-hidden="true"></a><span class="va">eegObj</span>.<span class="va">readMontage</span>( <span class="va">file</span> )<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>buildHeadModelFromTemplate</p></td>
<td><p>Builds an individualized head model that matches the channel space (sensor positions) of the subject. This methodology represents an alternative to cases where the MRI of the subject is not available. If no arguments are passed the program uses a default head model specified in mobilab.preferences.eeg.headModel</p></td>
<td><dl>
<dt></dt>
<dd><strong>templateHeadModelFile</strong>: pointer to the template head model
</dd>
<dd><strong>showModel</strong>: if true a figure with the resulting individualized head model is showed.
</dd>
</dl></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb2"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb2-1"><a href="#cb2-1" aria-hidden="true"></a><span class="va">templateHeadModelFile</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">preferences</span>.<span class="va">eeg</span>.<span class="va">headModel</span></span>
<span id="cb2-2"><a href="#cb2-2" aria-hidden="true"></a><span class="va">showModel</span> <span class="op">=</span> <span class="va">true</span></span>
<span id="cb2-3"><a href="#cb2-3" aria-hidden="true"></a><span class="va">eegObj</span>  <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb2-4"><a href="#cb2-4" aria-hidden="true"></a><span class="va">eegObj</span>.<span class="va">buildHeadModelFromTemplate</span>( <span class="va">templateHeadModelFile</span><span class="op">,</span> <span class="va">showModel</span>)<span class="op">;</span></span></code></pre></div>
<p>For plotting the resulting head model it uses the method <strong>plotHeadModel</strong>, explained below in this table.</p></td>
</tr>
<tr class="odd">
<td><p>plotMontage</p></td>
<td><p>Plots a figure with the xyz distribution of sensors, fiducial landmarks, and coordinate axes.</p></td>
<td><p>None</p></td>
<td><dl>
<dt></dt>
<dd><strong>hFigure</strong>: handle to the figure
</dd>
</dl></td>
<td><div class="sourceCode" id="cb3"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb3-1"><a href="#cb3-1" aria-hidden="true"></a><span class="va">eegObj</span>  <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb3-2"><a href="#cb3-2" aria-hidden="true"></a><span class="va">hFigure</span> <span class="op">=</span> <span class="va">plotMontage</span>( <span class="va">eegObj</span> )<span class="op">;</span></span></code></pre></div>
<p>This code should produce a figure like this:<br />
<a href="/File:plotMontage.png" title="wikilink"><a href="File:plotMontage.png">File:plotMontage.png</a></a></p></td>
</tr>
<tr class="even">
<td><p>plotHeadModel</p></td>
<td><p>Plots the different layers of tissue, the sensor positions, and their labels. It colors different regions of the cortical surface according to a defined anatomical atlas. Several interactive options for customizing the figure are available.</p></td>
<td><p>None</p></td>
<td><dl>
<dt></dt>
<dd><strong>hFigure</strong>: handle to the figure
</dd>
</dl></td>
<td><div class="sourceCode" id="cb4"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb4-1"><a href="#cb4-1" aria-hidden="true"></a><span class="va">eegObj</span>  <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb4-2"><a href="#cb4-2" aria-hidden="true"></a><span class="va">hFigure</span> <span class="op">=</span> <span class="va">plotHeadModel</span>( <span class="va">eegObj</span> )<span class="op">;</span></span></code></pre></div>
<p>The head model will look like this:<br />
<a href="/File:plotHeadModel.png" title="wikilink"><a href="File:plotHeadModel.png">File:plotHeadModel.png</a></a></p></td>
</tr>
<tr class="odd">
<td><p>artifactsRejection</p></td>
<td><p>Automatic artifact rejection routines developed by Christian Kothe. It is highly recommended to run this pipeline before running ICA. No segments will be removed from the resulting stream object, although hopeless segments will be marked as artifacts in the field artifactMask. The pipeline implements different cleaning strategies in the following order:<br />
1- <strong>remove flat-line channels</strong>, can be skipped making ''flatline_crit = 'off' ''<br />
2- <strong>high-pass filter</strong> the data, can be skipped making ''highpass = 'off' ''<br />
3- <strong>remove hopeless channels</strong>, can be skipped making ''channel_crit,'off' ''<br />
4- <strong>repair high amplitude short period bursts</strong>, can be skipped if ''burst_crit = 'off' ''<br />
5- <strong>remove hopeless time windows</strong>, can be skipped if ''window_crit = 'off' ''<br />
6- <strong>interpolate removed channels</strong> from its neighbors, can be skipped if <em>interp_crit_channel = false</em>.</p></td>
<td><dl>
<dt></dt>
<dd><strong>channel_crit</strong>: Criterion for removing bad channels. This is a minimum correlation value that a given channel must have w.r.t. at least one other channel. Generally, a fraction of most correlated channels is excluded from this measure. A higher value makes the criterion more aggressive. Reasonable range: 0.45 (very lax) - 0.65 (quite aggressive).
</dd>
<dd><strong>burst_crit</strong>: Criterion for projecting local bursts out of the data. This is the standard deviation from clean EEG at which a signal component would be considered a burst artifact. Generally a higher value makes the criterion less aggressive.Reasonable range: 2.5 (very aggressive) to 5 (very lax). One usually does not need to tune this parameter.
</dd>
<dd><strong>window_crit</strong>: Criterion for removing bad time windows. This is a quantile of the per-window variance that should be considered for removal. Multiple channels need to be in that quantile for the window to be removed. Generally a higher value makes the criterion more aggressive. Reasonable range: 0.05 (very lax) to 0.15 (quite aggressive).
</dd>
<dd><strong>highpass</strong>: Transition band for the initial high-pass filter in Hz. This is [transition-start, transition-end].
</dd>
<dd><strong>interp_crit_channel</strong>: If true, interpolates critical channels using local-linear spacial Gaussian kernel. It uses the coordinates of three neighbor sensors to reconstruct the signal of the hopeless channels.
</dd>
<dd><strong>channel_crit_excluded</strong>: The fraction of excluded most correlated channels when computing the Channel criterion. This adds robustness against channels that are disconnected and record the same noise process. At most this fraction of all channels may be fully disconnected. Reasonable range: 0.1 (fairly lax) to 0.3 (very aggressive); note that increasing this value requires the ChannelCriterion to be relaxed to maintain the same overall amount of removed channels.
</dd>
<dd><strong>channel_crit_maxbad_time</strong>: This is the maximum fraction of the data set during which a channel may be bad without being considered "bad". Generally a lower value makes the criterion more aggressive. Reasonable range: 0.15 (very aggressive) to 0.5 (very lax).').
</dd>
<dd><strong>burst_crit_refmaxbadchns</strong>: The maximum fraction of bad channels per time window of the data that is used as clean reference EEG for the burst criterion. Instead of a number one may also directly pass in a data set that contains clean reference data (for example a minute of resting EEG; this has to be done from the command line). Reasonable range: 0.05 (very aggressive) to 0.3 (quite lax).
</dd>
<dd><strong>burst_crit_reftolerances</strong>: These are the power tolerances beyond which a channel in the clean reference data is considered "bad", in standard deviations relative to a robust EEG power distribution (lower and upper bound).
</dd>
<dd><strong>window_crit_tolerances</strong>: These are the power tolerances beyond which a channel in the final output data is considered "bad", in standard deviations relative to a robust EEG power distribution (lower and upper bound).
</dd>
<dd><strong>flatline_crit</strong>: Minimum standard-deviation that a channel must have to be considered valid.
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>cobj</strong>: handle to the new object
</dd>
</dl></td>
<td><div class="sourceCode" id="cb5"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb5-1"><a href="#cb5-1" aria-hidden="true"></a><span class="co">% Executes the artifact rejection pipeline using default parameters.</span></span>
<span id="cb5-2"><a href="#cb5-2" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb5-3"><a href="#cb5-3" aria-hidden="true"></a><span class="va">artFreeObj</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">artifactsRejection</span><span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>plotOnScalp</p></td>
<td><p>Plot EEG data on the surface of the scalp.</p></td>
<td><p>None</p></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb6"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb6-1"><a href="#cb6-1" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb6-2"><a href="#cb6-2" aria-hidden="true"></a><span class="va">eegObj</span>.<span class="va">plotOnScalp</span><span class="op">;</span></span></code></pre></div>
<p>This method will pop-up a browser window like this:<br />
<a href="/File:plotOnScalp.png" title="wikilink"><a href="File:plotOnScalp.png">File:plotOnScalp.png</a></a></p></td>
</tr>
<tr class="odd">
<td><p>computeLeadFieldBEM</p></td>
<td><p>Solves the forward problem of the EEG using Boundary Element Method on a realistic geometry. It uses <a href="http://www-sop.inria.fr/athena/software/OpenMEEG/">OpenMEEG toolbox</a> [1]. The computed lead field matrix is stored as a file in the field leadFieldFile.<br />
References:<br />
[1] Gramfort, A., Papadopoulo, T., Olivi, E., &amp; Clerc, M. (2010). OpenMEEG: opensource software for quasistatic bioelectromagnetics. Biomedical engineering online, 9, 45. <a href="doi:10.1186/1475-925X-9-45">doi:10.1186/1475-925X-9-45</a><br />
[2] Valdés-Hernández, P.A., Von Ellenrieder, N., Ojeda-Gonzalez, A., Kochen, S., Alemán-Gómez, Y., Muravchik, C., &amp; A Valdés-Sosa, P. (2009). Approximate average head models for EEG source imaging. Journal of Neuroscience Methods, 185(1), 125–132.<br />
[3] Wendel, K., Malmivuo, J., 2006. Correlation between live and post mortem skull conductivity measurements. Conf Proc IEEE Eng Med Biol Soc 1, 4285-4288.<br />
[4] Oostendorp, T.F., Delbeke, J., Stegeman, D.F., 2000. The conductivity of the human skull: Results of in vivo and in vitro measurements. Ieee Transactions on Biomedical Engineering 47, 1487-1492.<br />
</p></td>
<td><dl>
<dt></dt>
<dd><strong>conductivity</strong>: conductivity of each layer of tissue, scalp - skull - brain, default: 0.33-0.022-0.33 S/m. See [2, 3, 4] for details.
</dd>
<dd><strong>orientation</strong>: if true, computes the orientation free lead field matrix, otherwise constrains the dipoles to be normal to the cortical surface.
</dd>
</dl></td>
<td><p>None</p></td>
<td><div class="sourceCode" id="cb7"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb7-1"><a href="#cb7-1" aria-hidden="true"></a><span class="co">% This example assumes a head model has been constructed for eegObj</span></span>
<span id="cb7-2"><a href="#cb7-2" aria-hidden="true"></a><span class="co">% See buildHeadModelFromTemplate for details of how to construct the</span></span>
<span id="cb7-3"><a href="#cb7-3" aria-hidden="true"></a><span class="co">% head model from a template.</span></span>
<span id="cb7-4"><a href="#cb7-4" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb7-5"><a href="#cb7-5" aria-hidden="true"></a><span class="va">conductivity</span> <span class="op">=</span> [<span class="fl">0.33</span> <span class="fl">0.022</span> <span class="fl">0.33</span>]<span class="op">;</span> <span class="co">% conductivity: scalp - skull - brain</span></span>
<span id="cb7-6"><a href="#cb7-6" aria-hidden="true"></a><span class="va">orientation</span>  <span class="op">=</span> <span class="va">true</span><span class="op">;</span>              <span class="co">% orientation free dipoles</span></span>
<span id="cb7-7"><a href="#cb7-7" aria-hidden="true"></a><span class="va">eegObj</span>.<span class="va">computeLeadFieldBEM</span>( <span class="va">conductivity</span><span class="op">,</span> <span class="va">orientation</span>)<span class="op">;</span></span></code></pre></div></td>
</tr>
<tr class="even">
<td><p>estimatePCD</p></td>
<td><p>Computes the posterior distribution of the Primary Current Density (PCD) given a topographic voltage. Being J a vector of PCD at each cortical dipole (vertices in the cortical surface) and V the EEG signal in channel space (measured on the scalp), the program computes the posterior distribution of the parameters J given the data V solving two levels of inference: 1) optimization of parameters J, and 2) optimization of hyper-parameters <span class="math inline"><em>α</em></span> and <span class="math inline"><em>β</em></span>. Level of inference 1 is addressed maximizing the posterior probability of the parameters J given the data V and hyper-parameters <span class="math inline"><em>α</em></span> and <span class="math inline"><em>β</em></span>:<br />
<span class="math inline">$P(J|V,\alpha,\beta) = \frac{P(V|J,\alpha)P(J|\beta)}{P(V|\alpha,\beta)}$</span> where <span class="math inline"><em>α</em></span> and <span class="math inline"><em>β</em></span> represent the precision of the noise in the scalp and the cortex (inverse variances).<br />
In level 2 the posterior of the hyper-parameters given the data and parameters is maximized:<br />
<span class="math inline"><em>P</em>(<em>α</em>, <em>β</em>|<em>V</em>) ≈ <em>P</em>(<em>V</em>|<em>α</em>, <em>β</em>)<em>P</em>(<em>α</em>, <em>β</em>)</span><br />
See Trujillo-Barreto et. al. (2004) for details.<br />
If the PCD is estimated at a single time point (one topography), the resulting inverse solution is theoretically equivalent to the method <a href="http://www.uzh.ch/keyinst/loreta.htm">sLORETA</a> described in Pascual-Marqui (2002). However, if the PCD is estimated in a continuous manner, the program uses updates equations for the hyper-parameters <span class="math inline"><em>α</em></span> and <span class="math inline"><em>β</em></span> derived from solving level of inference 2 mentioned above. Therefore, it is possible to track source activity under changes in noise levels at scalp and/or cortical scales. This last feature makes it suitable for online applications or long-lasting experiments because it can deal with changes in the conductivity of the scalp due to, for instance, sweating, and/or non-stationary brain dynamics at different time scales.<br />
References:<br />
: Trujillo-barreto, N. J, Aubert-Vazquez, E., Valdes-Sosa, P. A. (2004). Bayesian model averaging in EEG/MEG imaging. System, 21, 1300 – 1319. <a href="doi:10.1016/j.neuroimage.2003.11.008">doi:10.1016/j.neuroimage.2003.11.008</a><br />
<br />
: Pascual-Marqui, R.D., 2002. Standardized low-resolution brain electromagnetic tomography (sLORETA): technical details. Methods Find. Exp. Clin. Pharmacol. 24 (Suppl D.), 5 –12.</p></td>
<td><dl>
<dt></dt>
<dd><strong>latency</strong>: vector of latencies (in samples) specifying the topographic maps to invert.
</dd>
<dd><strong>maxTol</strong>: maximum tolerance in the convergence error of the hyperparameters, default: 1e-3
</dd>
<dd><strong>maxIter</strong>: maximum number of iterations, default: 100
</dd>
<dd><strong>gridSize</strong>: size of the grid where search for the first hyperparameters, default: 100
</dd>
<dd><strong>verbose</strong>: if true outputs messages about the convergence of the estimation process, default: true
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>J</strong>: Primary Current Density matrix, size number of verices in the cortical surface by number of latencies
</dd>
<dd><strong>cobj</strong>: if requested, an object is created to store the solution J
</dd>
<dd><strong>roiObj</strong>: if requested, an object is created to store the solution J collapsed in anatomical regions defined by the atlas
</dd>
</dl></td>
<td><div class="sourceCode" id="cb8"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb8-1"><a href="#cb8-1" aria-hidden="true"></a><span class="va">eegObj</span> <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb8-2"><a href="#cb8-2" aria-hidden="true"></a><span class="va">latency</span> <span class="op">=</span> <span class="fl">1369809</span><span class="op">:</span><span class="fl">1371345</span><span class="op">;</span>         <span class="co">% from 2675.5 sec to  2678.5 sec ( 3 seconds </span></span>
<span id="cb8-3"><a href="#cb8-3" aria-hidden="true"></a>                                   <span class="co">% in total = 1537 time points)</span></span>
<span id="cb8-4"><a href="#cb8-4" aria-hidden="true"></a><span class="va">J</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">estimatePCD</span>( <span class="va">latency</span> )<span class="op">;</span> <span class="co">% estimates the PCD (cortical maps) continuously</span></span>
<span id="cb8-5"><a href="#cb8-5" aria-hidden="true"></a>                                   <span class="co">% in 1537 samples</span></span>
<span id="cb8-6"><a href="#cb8-6" aria-hidden="true"></a><span class="va">V</span> <span class="op">=</span> <span class="va">eegObj</span>.<span class="va">data</span>( <span class="va">latency</span><span class="op">,</span> <span class="op">:</span>)<span class="op">&#39;;</span>     <span class="co">% correspondent topographical maps</span></span></code></pre></div>
<p><br />
<a href="/File:pcd_c.png" title="wikilink">334px × 480px</a><br />
The figure shows the topographic and estimated cortical PCD maps at selected latencies.<br />
All maps where computed using the code above. Observe how the center of the activity moves<br />
from the place where the Temporal, Angular and Supra-marginal Gyrus meet going up via the<br />
Parietal Inferior Gyrus, to Postcentral Precentral and Frontal areas.</p></td>
</tr>
<tr class="odd">
<td><p>plotOnModel</p></td>
<td><p>Plots cortical/topographical maps onto the cortical/scalp surface.</p></td>
<td><dl>
<dt></dt>
<dd><strong>J</strong>: cortical map size number of vertices of the cortical surface by number of time points
</dd>
<dd><strong>V</strong>: topographic map size number of vertices of the scalp surface by number of time points; if V is empty, a single color is used simulating the skin
</dd>
<dd><strong>figureTitle</strong>: title of the figure (optional)
</dd>
</dl></td>
<td><dl>
<dt></dt>
<dd><strong>hFigure</strong>: handle to the figure
</dd>
</dl></td>
<td><div class="sourceCode" id="cb9"><pre class="sourceCode matlab"><code class="sourceCode matlab"><span id="cb9-1"><a href="#cb9-1" aria-hidden="true"></a><span class="va">eegObj</span>  <span class="op">=</span> <span class="va">mobilab</span>.<span class="va">allStreams</span>.<span class="va">item</span>{ <span class="va">eegItem</span> }<span class="op">;</span></span>
<span id="cb9-2"><a href="#cb9-2" aria-hidden="true"></a><span class="co">% as a continuation of the example above,we can use plotOnModel to visualize</span></span>
<span id="cb9-3"><a href="#cb9-3" aria-hidden="true"></a><span class="co">% cortical and topographical maps interactively in the same figure</span></span>
<span id="cb9-4"><a href="#cb9-4" aria-hidden="true"></a><span class="va">eegObj</span>.<span class="va">plotOnModel</span>( <span class="va">J</span><span class="op">,</span> <span class="va">V</span>)<span class="op">;</span></span></code></pre></div>
<p><br />
The figure will look like this:<br />
<a href="/File:hms.png" title="wikilink"><a href="File:hms.png">File:hms.png</a></a></p></td>
</tr>
</tbody>
</table>

[Go to MoBILAB
classes](http://sccn.ucsd.edu/wiki/Mobilab_software#MoBILAB_classes)

The [headModel](https://github.com/aojeda/headModel) class encapsulates
common routines used for solving the forward and inverse problem of the
EEG and it is now hosted in a separate repository.