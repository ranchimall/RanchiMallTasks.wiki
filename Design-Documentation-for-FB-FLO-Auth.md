## Basic design outline

- customer table will be expanded to have flo_id as an additional field
- customer table will also have auth_random as the secret that needs to be encrypted
- Login Process: a given FLO ID will say it wants to authenticate. The server will send it a random number. The FLO ID has to digitally sign that random number. There will be replay attack protection. The random will be stored in customer table. The random needs to be refreshed every time a new login is generated. 
- the existing fb_id variable will have to be ORed with flo_id variable in order to maintain backward capability. 
- If the username is not present, then only FLO ID will be used as name. (Or we can make user ID  mandatory)
- We can have a second FLO ID too in system for important transactions (later)
- checkLoginStatus() is function that check authentication status at top of every page 
- User_id is also used which could either be primary key of the customer. Its referred to customerId in the DB

## Notes
1. Session Information not stored in Database
customer is the table with all the users
It only has active field or not active. Currently it does not store any session information. It just checks with Facebook whether the useris authorised whenever user authenticates. This system works as there is no sensitive or privacy related information in our database.

 So session and login tokens are not stored in DB
 We do not have record of when was login made

2. How Login status is checked in every page 
 CHECKLOGINSTATUS function is checked at top of every page
checkLoginStatus()
  
 EVERY FILES HAS THIS ON TOP
````php
 require_once '../includes/imp_files.php';
    
   if (!checkLoginStatus()) {
        return false;
    }
````

 AND THIS IS HOW THE LOGIN STATUS IS CHECKED
````php
function checkLoginStatus() {
    if(!isset($_SESSION['fb_id']) || !isset($_SESSION['user_id']) || !isset($_SESSION['user_name'])) {
        return false;
    }
    return true;
}
````

3. Notes about  fb_id

WE ARE INTERESTED IN Tfb_id
isset($_SESSION['fb_id'])
fb_id is a field in customer table 

4. Code for login verification

````php
//if logged in store user DB details
$fb_id = null;
$user_name = null;
$user_id = null;
$log_fullName = null;
$user_email = null;

if (checkLoginStatus()) {
    if (isset($_SESSION['fb_id'], $_SESSION['user_name'], $_SESSION['user_id'])) {
        $fb_id = $_SESSION['fb_id'];
        $user_name = $_SESSION['user_name'];
        $user_id = $_SESSION['user_id'];
    } else {
        redirect_to("logout.php");
    }
    $log_fullName = isset($_SESSION['full_name']) ? $_SESSION['full_name'] : '';
    $user_email = isset($_SESSION['email']) ? $_SESSION['email'] : '';
}
````

5. How does logout work

Code from logout.php

````php
<?php 
session_start();
session_destroy();
header("Location: index.php");         
?>
````

6. Code at header.php which also checks for user registration

````php
include_once 'fbconfig.php';
$validate_user = null;
if (isset($UserClass)) {
    if (isset($fb_id)):
        // check if user already registered
        $validate_user = $UserClass->is_fb_registered($fb_id);
        if($validate_user == "" || $validate_user == false) {
            redirect_to('index.php');
        }
    endif;
````

7. `fb_id` is being used at only one sql query. In classes/Users.php
````php
            $query = $this->db_connection->prepare("SELECT * FROM $this->customers_table WHERE `fb_id`=:fb_id");
            $query->bindValue(':fb_id', $fb_id, PDO::PARAM_STR);
            $query->execute();

            $rowCount = $query->rowCount();

            if($rowCount) {

                $user_obj = $query->fetchObject();

                $update_query = $this->db_connection->prepare("UPDATE $this->customers_table
                                                            SET `SaveDate`='$now'
                                                            WHERE `fb_id`=:fb_id
                                                            LIMIT 1");
                $update_query->bindValue(':fb_id', $fb_id, PDO::PARAM_STR);
                $update_query->execute();
````

8. We can change $fb_id at line 76 of fbconfig.php, and then $fb_id will be flo id from there oitself. 
````php
$fb_id = isset($profile['id']) ? $profile['id'] : null;
````
9. What is this in header.php
````php
$action_class_market = 'fb_log_in';
$action_class_buy_sell = 'fb_log_in';
````

10. All instances of fb_log_in

````php
/home/rohit/Documents/exchangeRawFiles/auth_version/floconfig.php:
   21  $fullName = isset($_SESSION['full_name']) ? $_SESSION['full_name'] : "";
   22  $user_logged_in = false;
   23: $action_class_market = 'fb_log_in';
   24: $action_class_buy_sell = 'fb_log_in';
   25  
   26  

/home/rohit/Documents/exchangeRawFiles/auth_version/js/main.js:
  418  function checkLoginStatusJS() {
  419  
  420:     $(document).on('click drop', '.fb_log_in', function (e) {
  421          e.preventDefault();
  422          $('#LoginModel').modal('toggle');

/home/rohit/Documents/exchangeRawFiles/auth_version/views/header.php:
   26  $fullName = isset($_SESSION['full_name']) ? $_SESSION['full_name'] : "";
   27  $user_logged_in = false;
   28: $action_class_market = 'fb_log_in';
   29: $action_class_buy_sell = 'fb_log_in';
   30  if(checkLoginStatus()) {
   31      $user_logged_in = true;


````
11. $_SESSION['user_id'] is defined in is_fb_registered function in Users.php. Later $user_id is populated using this.


## Impact Analysis on other part of the application

1. All pages use fb_id variable. So this variable needs to be preserved.
2. There are a couple of queries referencing data fields like email and last name, full name etc given by Facebook. They need to be expanded such that FLO ID is used in its place if the data is not available.
3. fb_id is being used. We need to copy old fb_id into flo_id for the system to work. And remove all references to old fb_id in db queries 
 
## Proposed lines of thoughts (none confirmed)
1. We could give an invitation link to people to enter their names and email. This will be an entra step
2. We could have a second FLO ID  to reset any data
3. flo_id will be a separate field
4. Initially we could just manually add the FLO ID to the names

## Things that will go out

1. from fbconfig.php: getLoginurl is from Facebook. And then this is also made available in footer.php

````php
} else {
    // replace your website URL same as added in the developers.facebook.com/apps e.g. if you used http instead of https and you used non-www version or www version of your website then you must add the same here
    $loginUrl = $helper->getLoginUrl('https://www.ranchimall.net/exchange/fbconfig.php', $permissions);
}
````

## Task List

1. Expand the database to add three more fields: flo_id, auth_random, floPublicKey. Modify the create DB script and backup functions appropriately (this is the anchor change. Everything gets fixed after this).
2. Modify fb_id variable to include changes if the user has flo_id. fb_id is being used. We need to copy old fb_id into flo_id for the system to work. And remove all references to old fb_id in db queries. And solve all inconsistencies.
3. Modify fbconfig.php to change the logic for flo_id, and remove any reference to Facebook authentication
4. Modify User registration logic in header.php and $UserClass->is_fb_registered($fb_id) at classes/User.php to check if the user is registered.
5. Change fb_log_in action to flo_log_in (just a variable name change)
6. floPublicKey can be entered when the login is done by user. We need to only add flo_id in the database.


## Expansion

### Independent Database for customers and FO IDs
1. Have a database of username and FLO IDs
2. Have people enter FLO IDs in that customer table
3. Link all applications with that FLO ID
4. Or you just have FLO IDs in your system
5. It will be easy to link customers if you had this system
6. You don't need this DB for anything except for customer convenience. Customer needs to enter his FLO ID only once. Authentication is independent. But it might lead to surveillance.
7. Its very easy to do it later. And this will lead to unnecessary scope expansion. 

## Execution Report
1. FLO Authentication project is moved to execution phase.
2. Three items in task list has to be done.
3. Table alter commands (one time)
````sql
ALTER TABLE `customer` ADD `flo_id` TEXT NOT NULL AFTER `is_active`, ADD `auth_random` TEXT NOT NULL AFTER `flo_id`;
````
4. Modified text in header.php to Continue using FLO Address from Continue using Facebook which was earlier.
5. Changed Line 10 in header.php from fbconfig.php to floconfig.php
6. Created a new function is_flo_registered in Users.php
7. Made a big change in header.php which is guaranteed to fail right now

````php
    if (isset($flo_id)):
        // check if user already registered
        $validate_user = $UserClass->is_flo_registered($flo_id);
        if($validate_user == "" || $validate_user == false) {
            redirect_to('index.php');
        }
    endif;
````
8. Added two functions check_flo_id_registration staus, and check_flo_id_active status with binary true or false return value in Users.php
9.