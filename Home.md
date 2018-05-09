Welcome to the AngularServiceBasedOnEnviorment wiki!

I'm new to angular and to GIT. so my hope is to learn both- will post self contained small code snippets for my future self or anyone else. 

this snippet will inject a different service based on what environment the app is running in, PROD vs DEV etc.

Steps i took to create this, in order
* _ng new AngularServiceBasedOnEnviorment_
* _npm build_
* _ng g i data-service\i-data-interface (see code)_*
* _ng g m data-service\prod-data-service --flat (see code)_
* _ng g m data-service\dev-data-service --flat (see code)_


