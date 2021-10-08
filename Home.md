# Documentation
  
## Summary
- [Name](#Name)
- [Synopsis](#Synopsis)
- [Description](#Description)
- [Flags](#Flags)

### Name
- cfa - Highly customizable tool for create flask applications

### Synopsis
- cfa [options] PROJECT_NAME

### Description
- Copy a customizable predefined template and set some default configurations that the most of flask projects have in common

### Flags

**-t, --test**  
- Append the [pytest](https://docs.pytest.org/en/6.2.x/contents.html) and setup a test folder file to your configuration
  
**-b, --basic**
- Install only the essential of for a flask project run
  
**-l, --log**
- The log mode, in this mode all the warnings and errors will be redirected to a log file generated while the program is running
  
**-o, --orm**
- Orm mode, this mode craete a sctructure based on Flask Factory, using ORM and [MVC](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
  
**-d, --default**
- This is the default mode that create a project based [Flask Factory Pattern](https://flask.palletsprojects.com/en/2.0.x/patterns/appfactories/)

**-h, --help**
- Show the helper message

