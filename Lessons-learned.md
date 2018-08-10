1) Error: ImportError: No module named "pt.mv" 
One project cannot have the same first package name as the libs. Ex: 
connectionDB
  pt
    mv
For this example connectionDB is a lib and will be used in DaoFramework.
DaoFramework
  pt
    py

When the compilation running the path of pt.mv wont be found, because the module pt is from the DaoFramework. I dont know how use references in this case. The fix that I done for it was rename the packages from both projects.


