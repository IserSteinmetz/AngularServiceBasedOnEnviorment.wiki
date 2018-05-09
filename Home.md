I'm new to angular and to GIT. so my hope is to learn both- will post self contained small code snippets for my future self or anyone else. 

this snippet will inject a different service based on what environment the app is running in, PROD vs DEV etc.

Steps I took to create this, in order
* _ng new AngularServiceBasedOnEnviorment_
* _npm build_
_* add environmentName to both environment files_
* _add environemtName to app.component (ts and html) (for testing purposes)_
* _ng g i data-service\i-data-interface (see code)_*
* _ng g m data-service\prod-data-service --flat (see code)_
* _ng g m data-service\dev-data-service --flat (see code)_
* _ng g m data-service\abstract-data-service --flat (see code)_
_* Add serviceToUse to both environment files_
* _Edit app.module providers section and new function and wala_

Now NG Serve --prod will use the prod service. !!


Note the ng **build** --environment dev will load the environment file based on the config of angular.json file
              "fileReplacements": [
                {
                  "replace": "src/environments/environment.ts",
                  "with": "src/environments/environment.prod.ts"
                }


