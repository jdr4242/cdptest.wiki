# How to convert a distributed gluster volume to distributed-replicated

Login to a gluster pod and run following gluster commands

-   Delete current gluster volume– **this will not delete data**  

             gluster volume stop $volume force

             gluster volume delete $volume

    -   Create replicated gluster volume adding mirror brick. Start the
        volume and enable quota.  

             gluster volume create $vol replica 2 $brick1 $brick2 force

             gluster volume start $vol

             gluster volume quota $vol enable

             gluster volume quota $vol limit-usage / $size

    -   Run heal command for gluster to replicate & sync data on mirror
        bricks  

            gluster volume heal $volume full
