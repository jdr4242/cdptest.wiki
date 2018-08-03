# How to remove bricks from Replicated Gluster volume

Login to a gluster pod and run following gluster commands

-   Start remove brick  

         gluster volume remove-brick $volume replica 2 $brick start

-   Check the status of this remove bricks  

         gluster volume remove-brick $volume replica 2 $brick status

-   When the gluster volume remove-brick VOLNAME BRICK status command
    displays the status as Completed commit remove-brick operation  

         gluster volume remove-brick $volume replica 2 $brick commit
