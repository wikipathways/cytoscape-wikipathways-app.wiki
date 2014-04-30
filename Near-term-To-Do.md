* Opening linked pathway (right click menu on pathway node)
 * Pathway view: open NEW pathway view for WP pathway if identifier present
 * Network view: merge pathways in superpathway as network with unification identifiers
* Right click on any node - find other pathway in which the element is present (opens webservice dialog and launches query - for now with label)
* Select multiple nodes - right click - perform AND query in webservice dialog
* in webservice dialog - right click on search result - add to network view option
* Export to GPML
* Option to merge into current network view
* Use annotations for labels, states, groups, etc.
* Fix bug to prevent network collections from having the same name. (Not possible to import data onto a network collection if it has the same name as another.)
* In GpmlReaderTask, properly implement getNetworks() and buildCyNetworkView().
* Support reading of GPML files through command line task