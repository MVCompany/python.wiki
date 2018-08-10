1) package: one project cannot have the same first package name as the libs. Ex: 
connectionDB
  pt
    mv

DaoFramework
  pt
    py

In the case dao use the connectionDB lib. When the compilation running the path of pt.mv wont be found, because the module pt is from the DaoFramework. I dont know how use references in this case.


