The Nylas Ruby SDK is officially breaking backwards compatibility in order to provide a more modern ruby focused user experience.

This includes:

* Keyword args over positional args. 
* More YARD documentation!
* Models and Queries will conform (pretty closely) to ActiveModel and ActiveResource.
* Separating out the modeling layer from the "just let me retrieve arrays of hashes plz" layer.
* And probably more.

In doing so, version 4.0 will keep as much backwards compatibility as possible with the 3.X series while marking most of the interfaces that don't support the above goals as deprecated. 5.0 will then remove those deprecated features (likely not until 2019 or 2020)

This means upgrading from 3.X to 4.0 should be relatively painless, while 4.X to 5.0 will require more significant code changes you can make over a longer period of time.

Upgrading from 3.X to 4.0 may require code changes in the following cases:

  * You are using our delta streaming API.
  * (More to be found)... Sorry


### Keeping the Streaming API
The Delta Streams API is super useful for a number of our users; however we have chosen to split it into it's own package. See https://github.com/nylas/nylas-ruby/pull/151/ for more details. To continue using the Delta Stream API, change your Gemfile to use `nylas-streaming` instead of `nylas`. 

#### But Why?
The Ruby Streaming SDK depended on [`yajl`](https://github.com/brianmario/yajl-ruby) and [em-http-request](https://github.com/igrigorik/em-http-request). Both of these libraries are fabulous, but we prefer to keep a lower upstream dependency graph especially if the dependency isn't being used throughout the rest of the library.