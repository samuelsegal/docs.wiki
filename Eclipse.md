## Auto import static imports 
1. Window > Preferences > Java > Editor > Content Assist > Favorites 
2. click static import links  
3. Add new members or types   
4: This seems to only work using ctl-space, not with ctl-shift-o for auto imports. 
Note: Some static methods do not work with this. For instance org.hamcrest.Matcher.any works with ctl-space though org.mockito.ArgumentMatchers.any does not. I think this MAY be due to the return type of mockito being generic? Not 100% sure at moment.  

## Search for classes in maven repositories  
1. ctl-shift-t
2. Begin typing name of class to search for

## Project Facets - there is hope  (This must have been related to an issue when building dynamic web apps)
1. Click on your project folder.
2. Go to Window > Show View > Navigator
3. Go to Navigator and expand the .settings folder Open org.eclipse.wst.common.project.facet.core.xml file
```
<?xml version="1.0" encoding="UTF-8"?>
<faceted-project>
  <fixed facet="wst.jsdt.web"/>
  <installed facet="jst.web" version="2.3"/> -< Change to 3.1 or what ever  
  <installed facet="wst.jsdt.web" version="1.0"/>
  <installed facet="java" version="1.8"/>
</faceted-project>
```
4. Change the version like this  <installed facet="jst.web" version="3.1"/> Save
5. Just update your project. Right Click on The Project Folder > Maven > Update Project > Select the Project and click 'Ok'