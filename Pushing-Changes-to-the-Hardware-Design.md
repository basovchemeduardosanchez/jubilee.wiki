## Updating a Part Checklist
* [ ] Regenerate the relevant instruction sets
* [ ] Re-export the corresponding STL file
* [ ] Re-export the STEP file for the whole assembly
* [ ] Re-export the Solidworks file with the pack-and-go feature

## Renaming a Part Checklist
* [ ] Follow everything in [Updating a Part Checklist](https://github.com/machineagency/jubilee/wiki/Pushing-Changes-to-the-Hardware-Design#updating-a-part-checklist)
* [ ] Add new exported file to the [Fabrication Outputs](https://github.com/machineagency/jubilee/tree/master/frame/fabrication_exports) folder
* [ ] Delete the old file to-be-replaced
* [ ] Update wiki links to exported file to point to the new file depending on whether it was [3D Printed](https://github.com/machineagency/jubilee/wiki/Parts-to-3D-Print) or [Laser Cut](https://github.com/machineagency/jubilee/wiki/Parts-to-Laser-Cut)


## Creating an Official Release
Create a tag that marks the git commit with t
    
    git tag -a v2.0.2 9fceb02 -m "jubilee v 2.0.2"
    
where the tag is the short version of the commit hash. If you are on the commit that you want to create the release from, you can find the commit hash with:
    
    git rev-parse --short HEAD
    
Then push it:
    
    git push origin v2.0.2
    
See [Creating a Release](https://help.github.com/en/github/administering-a-repository/managing-releases-in-a-repository#creating-a-release) for the last bit!