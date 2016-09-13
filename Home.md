Welcome to the AssetHandler wiki!

### General idea of the project.
The Asset handler uses multiple containers to store the assets.  
Each container should have a unique name, and each asset in the container should in turn have a "container unique" name. That means that an asset in the "scripts" container could be named `bootstrap` while an asset in the "styles" container could be named the same.  
  
Each container is specified in the configuration file but could - if wanted - be created from the code too.  
  
The first thought was to make the project as minimal as possible and make it as easily customisable as possible without having to edit any of the package code.  
  
#### Table of contents.

+ [Home]()
+ Containers
  - [[Add and Remove containers from code|Adding-and-removing-containers-from-code]]
  - [[Change path or Url in code|Change-base-path-or-url-in-code]]
+ Assets
  - [[Adding assets|Adding-assets]]
  - [[Print assets|Print-assets]]
  - [[Remove assets|Removing-assets]]
  - [[Versioning of assets|Versioning-of-assets]]
+ Misc
  - [[Print pattern|print-pattern]]