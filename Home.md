Jamie:

I made some progress today. Changes are listed in the application_controller.rb file, but not that I realize I can use the projects wiki, I'll post them here as well. See below.

1. Styled events index and 'edit user profile' page

2. Moved options bar out of application layout to prevent errors on access pages. I prevent the options bar from appearing on the new users page (when user is making an account and therefore not logged in) by using layout :resolve_layout, and then setting the layout separately depending on the action (see private method in controller).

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

6. Completed CRUD for Users and Events
The hard part was dealing with the password field.
As I understand it, our encryption gem forces the validation of a password on update and create. Therefore, when updating only non-password fields, the model would complain that the password is not valid, even though we aren't updating it. So to fix it, I had to figure out a way to communicate between the controller and the model. I did this with a skip_val variable (see User controller and model). Basically, the functionality is that when updating non password fields, the validation is turned off.
I broke updating accounts into three parts, only one of which can be done at a time: update general info, update picture, and update password.

CRUD for events was pretty straightforward.

7. Added Pagination
My solution is messy. basically, combining pagination with searching and filtering was difficult because the category/search term and the corresponding events needs to be maintained across page switches. Since I couldn't figure out how to pass an array along with a redirect call I basically had to duplicate the events Index page for filtering and searching, violating the DRY principle. However, from a user's perspective pagination works as one would expect. I set 5 results per page for testing, but we should probably change it back to 10.