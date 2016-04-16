Jamie:

I made some progress today. Changes are listed in the application_controller.rb file, but not that I realize I can use the projects wiki, I'll post them here as well. See below.

1. Styled events index

2. Moved options bar out of application layout to prevent errors on access pages

3. Completed password validation

4. Added an image placeholder: 
http://stackoverflow.com/questions/9646549/default-url-in-paperclip-broke-with-asset-pipeline-upgrade
(the second answer)

5. Implemented Filtering using gem sunspot
after bundle install run:
rake sunspot:solr:start
before starting server 

to stop run:
rake sunspot:solr:stop


if not working try running
rake sunspot:reindex
and restarting the server