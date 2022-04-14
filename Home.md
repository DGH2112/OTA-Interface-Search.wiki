<h2>Overview</h2>

I wrote this application to help me (and hopefully you) to find Open Tools API (OTA) interfaces, methods and properties and understand how to get to those interfaces or methods/properties from other interfaces.

![](https://github.com/DGH2112/OTA-Interface-Search/blob/Development/Images/OTAIntSearchMain.png)

The interface of the application is hopefully fairly simple. There are 2 main tabs to the interface. One contains the list (filtered) of interfaces, methods and properties from the files you've asked to be searched and a second tab contains the list of files to search. The bottom panel of the first tab contains a view of the source code for the item you have selected above and the second tab contains a tree view of paths to get to the interface/method or property you have selected above.

<h2>Setup</h2>

To set up the application, first, go to the second main tab and click the add button at the bottom of the tab to add a search path.

![](https://github.com/DGH2112/OTA-Interface-Search/blob/Development/Images/OTAIntSearchSearchList.png)

You will be asked to browse to a path, so browse to you installation of RAD Studio and to the <code>ToolsAPI</code> folder in the <code>Source</code> directory. (for instance <code>C:\Program Files (x86)\Embarcadero\Studio\18.0\Source\ToolsAPI\</code>).

![](https://github.com/DGH2112/OTA-Interface-Search/blob/Development/Images/OTAIntSearchBrowse.png)

By default the file filter will be <code>ToolsAPI.pas</code>. You can change this to a file wildcard search to include all <code>.pas</code> files (for instance <code>*.pas</code>). As you add search paths the application will search those paths and present a list of interfaces, methods and properties of those interfaces.

Also, note that you can now select (check) which paths are being searched.

<h2>Searching</h2>

The list of interfaces and their methods and properties can be filtered (searched for) by typing a regular expression into the filter box at the top of the main tab. I'm not going to list the regular expression syntax here however I've used the <code>TRegEx</code> class from RAD Studio which implements the <a href="http://perldoc.perl.org/perlre.html">Perl 5 Regular Expression</a> syntax.

When you type a filter criteria there is a small delay and then the tree view of the interfaces and their methods and properties are filtered.

If you hover the mouse over an interface, method or property you will get a hint containing the interface, method or property along with the associated comment if it exists in the source code.

<h2>Viewing Code</h2>

When you select an item in the interfaces/methods/properties list the code preview pane will display the underlying source code for you as follows:

* Selecting a filename displays the start of the source code file selected;
* Selecting an interface displays the interface definition centred in the viewer;
* Selecting a method or property displays the method or property definition centred in the viewer.

<h2>Viewing Code Paths</h2>

If when you select an interface, method or property and you are on the Code Tree bottom tab the application will search all the permutations that will provide you with access to that interface, method or property. It will also highlight the shortest path to the interface, method or property from a service interface.

![](https://github.com/DGH2112/OTA-Interface-Search/blob/Development/Images/OTAIntSearchCodeTree.png)

The code tree view will also display some special nodes while searching as follows:

* Service Interfaces: An interface of the form <code>IOTAXxxxxServices</code> that can be obtained from the <code>BorlandIDEServices</code> global variable;
* Notifiers: Notifier interfaces with paths to the addition of the notifier to the IDE;
* Castings: Numerous interfaces obtained from casting one interface to another;
* Loops where the path can loop round to a position further towards the start of the current path.

Please note that the number of permutations that can be found can be in the hundreds of thousands and even up towards the million mark. Because of this, it can take a number of seconds to find all the permutations which are then displayed in a collapsed tree view with the shortest path to the interface, method or property expanded and highlighted.

The small panel below attempts to summarise the path to the interface.

<h2>Target Searches</h2>

In version 1.1 you can now do a targeted search by entering a second search criterion in the Target Search box at the top of the main Interfaces tab.

![](https://github.com/DGH2112/OTA-Interface-Search/blob/Development/Images/OTAIntSearchTargetSearch.png)

This adds a second highlight to any code shown in the tree views but more importantly, it limits (filters) the OTA Code Tree at the bottom of the application to only show search paths to nodes that match the target search criteria.
