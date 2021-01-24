# Introduction

If you're a content creator writing lessons or a dev setting up the environment locally, there are a few common bugs that we found during our initial stage. Here's a compilation below and their linked *working* solutions.

### Unable to load the EventMachine C extension; To use the pure-ruby reactor, require 'em/pure_ruby'

#### Error Message
C:/Ruby27-x64/lib/ruby/gems/2.7.0/gems/eventmachine-1.2.7-x64-mingw32/lib/rubyeventmachine.rb:2:in `require': cannot load such file -- 2.7/rubyeventmachine (LoadError)

This error usually occurs after running `npm start`
This comes from a wrong version of the eventmachine gem being pointed to. 

#### Fix
* Ensure you have just `eventmachine (1.2.7)` in your Gemfile.lock folder, and remove the `eventmachine (1.2.7-x64-mingw32)
* Then follow: [this issue on github for the fix](https://github.com/oneclick/rubyinstaller2/issues/96)