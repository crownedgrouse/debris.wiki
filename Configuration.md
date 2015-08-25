# Configuration

## Global configuration variables
`name` (type) : default value

* `address` (string) : "0.0.0.0"
* `port` (integer) : 8000
* `backend` (atom) : **inets** 
* `document_root` (string) : "priv/www"
* `repositories` (atom or string list) : ["debian"]
* `suites` (string list) : ["unstable", "testing", "stable"]
* 

## Override-able configuration variables

Some variables can be overridden if necessary per repository, otherwise global variable apply.

* suites
* components

 