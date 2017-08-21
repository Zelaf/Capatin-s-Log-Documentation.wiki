#### EDSM Panel

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/ec/9c/ec9cfce0-e08a-4475-86d8-e8b4be1c7501/031_cl_edsm_idle.png__908x515_q85_crop_subsampling-2_upscale.jpg)

This panel adds the beginnings of EDSM support to Captain's Log.  
At the moment, you can download EDSM's Nightly Dump. This is a very large file containing all the star systems and their coordinates, known to EDSM (submitted to EDSM by users of various other 3rd party tools).  
From this, CL2 will import all these star systems and coordinates to a standalone EDSM.db database. This can then be used to search for star systems/coordinates when setting a Target Destination in CL2.  
*NOTE : The size of the EDSM Nightly Dump is quickly increasing every day. At time of writing, it is 1GB. The EDSM.db database created from this file is 520MB. Make sure that you have sufficient hard disk space to accomodate a download and an import.*

To initiate a download and import a Nightly Dump from EDSM, simply click  **Download and Import Nightly Dump of star systems + coordinates**.

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/d5/4b/d54be5a8-aae1-4e3e-8a8f-399616c152fd/032_cl_edsm_downloading.png__898x176_q85_crop_subsampling-2_upscale.jpg)

The download will begin. When this is done, CL2 will scan the file and count the number of star systems+coordinates within it.

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/7b/1d/7b1df782-355b-4645-a9d0-af579ad979c9/033_cl_edsm_counting.png__896x176_q85_crop_subsampling-2_upscale.jpg)

After counting, CL2 will now import these systems+coords into a standalone database called EDSM.db ...

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/91/53/9153f5f1-5236-4328-95a2-85d3e77c3a1e/034_cl_edsm_adding.png__898x176_q85_crop_subsampling-2_upscale.jpg)

When all systems have been added - the additions to the EDSM database will be commited to the hard drive...

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/56/f3/56f3e483-bc96-458c-b89b-c26a8350d250/035_cl_edsm_commiting.png__899x174_q85_crop_subsampling-2_upscale.jpg)

At this point, the download and import operation has been completed.  
These operations are performed as background tasks, so you can click the close button of the EDSM Panel once you have initiated the download/import operation and continue to use Captain's Log 2 as normal.  
Lastly, whilst the download/import operation is running, searching the EDSM database will be disabled, until this operation completes.

#### Setting a Target Destination
Setting a target destination allows you to see how far away you are in LY from your current galactic position to that target system.  
To do this, click the pushbutton on the Info panel or press the keyboard shorcut of **ALT-D**. The Target Destination panel will be displayed.  

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/08/da/08da4fe5-f153-4e80-9ae7-c2d3a57adde2/036_cl_targetdestination_idle.png__910x514_q85_crop_subsampling-2_upscale.jpg)

##### Manual destination input
You can type a destination name in the field marked "Dest. Name", then input Galactic Coordinates in the X, Y, and Z entry fields. Once done, you can click **Set Destination**. CL2 will then display that name and the distance to there on the main CL2 window and the Overlay widget.
##### Searching for star systems
Type a partial name of a star system (minimum of 3 characters), or a whole sector name, or a specific full system name, and press **RETURN** in order to start a search.  
Captain's Log will search its own GALAXY.db database for this name or partial name and display the results in the table.

If you have previously downloaded and imported an EDSM Nightly Dump, then the checkbox called **Include EDSM DB** will be displayed (except whenever there is a EDSM Nightly Dump download and Import operation taking place in the background). To include searching in the EDSM database, make sure the box is checked before you initiate a search. CL2 will let you know that it is searching which databases.

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/9a/37/9a3728d0-afff-4883-b773-588321cf4028/037_cl_targetdestination_search.png__909x515_q85_crop_subsampling-2_upscale.jpg)

The time it takes to search depends on your search term and number of items matching the term.

To pick a specific system name from the search results, click on that entry in the results table and then click **Set Destination**.

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/e9/ef/e9ef8cf4-5e72-4914-b4c2-8540f949cba7/038_cl_targetdestination_results.png__910x515_q85_crop_subsampling-2_upscale.jpg)

Captain's Log will then set that destination and will display it on the Info panel on the main window and on the Overlay.

![](https://captainslog.scarygliders.net/media/filer_public_thumbnails/filer_public/93/8d/938dfd86-41fb-481e-b9a5-9ca52eb558ce/039_cl_targetdestination_set.png__502x209_q85_crop_subsampling-2_upscale.jpg)