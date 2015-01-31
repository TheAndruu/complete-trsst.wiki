Task list

	DONE -- multimodule gradle project
	DONE -- update package structure
	DONE -- add interface with method to create post with text/feedid
	DONE -- add method to display feed by id
	DONE -- without db yet, get atom feed working on in-memory list<Dtos> or whatnot
	DONE -- move into fork of trsst
	DONE -- got debug working -- right click on Application.java and "debug as - spring boot app"
	DONE -- digital signatures working in xml
	DONE -- verify signatures appearing in feeds
	DONE -- clean up code to make it all look nice
	DONE -- write tests
	DONE -- update module with 'get/setIsSigned"
	DONE -- refactor module to be trsst-relevant
	DONE -- need oracle jdk
	DONE -- switch to using EC keys
	DONE -- web service to take signed xml as input, that can be verified on server
	DONE -- update in memory operations to store entry xml
	DONE -- construct feed showing signed entries and return on url fetching
	DONE -- class to create Feed element (using rome?)
	DONE -- verify that feed signature validates in a unit test
	DONE -- verify feed signature doesn't include Entry content!
	DONE -- junit test to post feed element to URL
	DONE -- class to create entry element (rome?)
	DONE -- junit test to post entry element to url
	DONE -- update URL endpoint to require posting of Feed along with Entry together
	DONE -- that way feed signature / updated date will always be set by client, since server can't do it
	DONE -- add creation of feeds
	DONE -- only allow entry to be posted to feed if public key matches feed's public key
	DONE -- finish integration test
	DONE -- where to put trsst db files? user home
	DONE -- use embedded orient db 
	DONE -- lucene indexing and search endpoint
	DONE - add encryption utilities
	DONE -- add encryption to existing atom api
	DONE -- add public key element to feed (needed for sending private messages)
	DONE -- add encryption key
	DONE -- add predecessor node
	DONE -- added continuous integration to github project (travis-ci)
	DONE -- convert Entry IDs to use Trsst convention of urn:entry:feed:time
        DONE -- beef up Trsst ROME module
        -- add button at top to log in with private key
	-- add creation of new account
	-- lay out resizable panel to hold feeds with list of followed feeds on left and display on right
	-- lay out text area to post and button to submit entry
	-- add creation of new directory if doesn't exist in home dir (also add to server part for db)
	-- add saving of private key on local filesystem to keystore
	-- add logout 
	-- consume atom feeds with rome api
	-- move 'rome' packages to their own project / jar?
	-- mentions
	-- tags