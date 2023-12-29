Welcome to the sfdx-devhub-pool wiki!

## Installation 

### Install npm module

npm i sfdx-devhub-pool   ( added 1169 packages in 1m )

**npm i -g sfdx-devhub-pool**

### Create symlink with sfdx

1) where npm
2) **sfdx plugins:link C:\Users\<username>\AppData\Roaming\npm\node_modules\sfdx-devhub-pool**
   ( @salesforce/cli: linking plugin sfdx-devhub-pool... done )

https://www.npmjs.com/package/sfdx-devhub-pool

## Help

**sfdx devhubpool:org:create --help**
create a scratch org from pooled devhub orgs

USAGE
  $ sf devhubpool org create [-p <array>] [-f <filepath>] [-d <integer>] [-c] [-n] [-a <string>] [-s] [-w <integer>] [-u
    <string>] [--apiversion <string>] [--json] [--loglevel trace|debug|info|warn|error|fatal]

**FLAGS**
*   -a, --setalias=<value>                              set an alias for for the created scratch org
*   -c, --noancestors                                   do not include second-generation package ancestors in the scratch org
*   -d, --durationdays=<value>                          duration of the scratch org (in days) (default:7, min:1, max:30)
*   -f, --definitionfile=<value>                        path to a scratch org definition file
*   -n, --nonamespace                                   creates the scratch org with no namespace
*   -p, --devhubpoolusernames=<value>                   username or alias list for the pooled dev hub orgs
*   -s, --setdefaultusername                            set the created org as the default username
*   -u, --targetusername=<value>                        username or alias for the target org; overrides default target org
*   -w, --wait=<value>                                  the streaming client socket timeout (in minutes) (default:6, min:2)
*       --apiversion=<value>                            override the api version used for api requests made by this command
*       --json                                          format output as json
*       --loglevel=(trace|debug|info|warn|error|fatal)  [default: warn] logging level for this command invocation

**DESCRIPTION**
  create a scratch org from pooled devhub orgs

**EXAMPLES**
*  $ sfdx devhubpool:org:create -p admin@hub01.example.org,admin@hub02.example.org -f config/enterprise-scratch-def.json -a TestOrg1
*  $ sfdx devhubpool:org:create -p admin@hub01.example.org,admin@hub02.example.org -a MyDevOrg -s edition=Developer
*  $ sfdx devhubpool:org:create -p admin@hub01.example.org,admin@hub02.example.org -f config/enterprise-scratch-def.json -a OrgWithOverrides username=testuser1@mycompany.org

## Create a pool of scratch orgs