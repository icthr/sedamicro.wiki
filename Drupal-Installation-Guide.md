
* create user and db, grant all access to this DB to user added just added.

    # drush dl drupal –drupal-project-rename=example  
    # cd example  
    # drush dl drupal --drupal-project-rename=example  
    # cd example  
    # drush site-install standard --db-url='mysql://[db_user]:[db_pass]@localhost/[db_name]' --site-name=Example  

* wait for a line like this:
> Installation complete.  User name: admin  User password: y4z6KqCuAt

* If you do not wish to use mod_rewrite to change the URLs to “clean” URLs, you can disable it:

    # drush vset clean_url 0 –yes  
    # drush dl ctools s3fs libraries system awssdk2 composer_manager  
    # drush en composer_manager  
    # drush en ctools s3fs libraries system awssdk2 composer_manager  
    # cd sites/all/libraries/  
    # mkdir awssdk2  
    # cd awssdks  
    # wget https://github.com/aws/aws-sdk-php/releases/download/2.6.3/aws.zip  
    # unzip aws.zip  
    # cd ../../../../  
* correct ownership of files: https://www.drupal.org/node/244924
* go to reports, and make sure no outstanding errors are there
* go to Configuration > S3 and add the keys to your S3. Make sure you have already created a bucket. You can add keys here: http://blogs.aws.amazon.com/security/post/Tx1R9KDN9ISZ0HF/Where-s-my-secret-access-key

* Now you in Configuration> Filesystem can even change the default file location to be S3
++download and install SedaMicro:

    # cd sites/all/modules/  
    [[[to add: will be the git command to clone SedaMicro repo]]]  
    # drush en sedamicro  

* send the URL to users: [website]/[drupal_folder: 'example' in above]/sites/all/modules/sedamicro/seda_up.php
* They add it to their app under settings menu (once), or can directly use their browser to access it.

Note: the steps above will allow files to be uploaded to S3. You will need a plugin -from many such plugins- to show the uploaded files.
