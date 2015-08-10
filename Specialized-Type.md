The basic idea of ''specialized types'' is to provide the test generator ([[API Sanity Checker]]) with enough information to generate correct invocation of the target interface in a typical use case and check basic constraints on the return value. The issue is that, for many interfaces, correct invocation requires preparing correct environment and correct parameter values. And this in turn may require calling other interfaces. Specialized type (or "semantic type" of parameter) include information about various initialization means for various environments. Such information can be reused for multiple interfaces each time the same semantic types are used, which greatly speeds up the development. Correct values for simple types are created by generator completely automatically. When an interface has initialization means assigned for all of its parameters (and if necessary for initial environment), the generator can automatically compose a test for this interface.

Test development process consists in creating the complete collection of specialized types for the library. Testing of libraries with numerous interfaces by this methodology requires relatively small effort per test and thus is cheap enough. The efficiency is best revealed for interface sets with the number of interfaces starting from hundreds.

== C/C++ Language Extensions ==
Attributes of specialized type should be described on C/C++ language extended by the following instructions:
* '''$(type)''' - instruction initializing an instance of data type.
    void create_QAbstractProxyModel(QAbstractProxyModel* Obj)
    {
        Obj->setSourceModel(<span style='color:Brown;'><b>$(QAbstractItemModel*)</b></span>);
    }
* '''$[interface]''' - instruction for interface call with properly initialized parameters.
    xmlListPtr create_filled_list()
    {
        xmlListPtr l=<span style='color:Brown'><b>$[xmlListCreate]</b></span>;
        int num=100;
        xmlListPushBack(l,&num);
        return l;
    }
* '''$0''' - an instance of the specialized type.
    /*initialize "doc" property of the associated parameter*/
    <span style='color:Brown;'><b>$0</b></span>->doc = xmlParseMemory("<p/>",4);
* '''$1''', '''$2''', '''...''' - references to 1st, 2nd and other interface parameters.
    /*initialize "next" field of the first parameter by the second parameter*/
    <span style='color:Brown;'><b>$1</b></span>->next=<span style='color:Brown;'><b>$2</b></span>;

    /*write first parameter to the second parameter*/
    <span style='color:Brown;'><b>$2</b></span>.write(<span style='color:Brown;'><b>$1</b></span>);
* '''$obj''' - reference to the object that current method calls on (C++ only).
    /*call setStyle() method on the object*/
    <span style='color:Brown;'><b>$obj</b></span>.setStyle(Qt::DotLine);

== Attributes of Specialized Type==
Specialized type has the following attributes:
* '''name''' - Name of the specialized type
* '''data_type''' - Name of the associated real data type (QObject*, int, xmlChar ...) or the list of such types (one per line)
* '''value''' - Value for initialization (true, 1.0, "string")
* '''pre_condition/post_condition''' - Pre/Postcondition on associated function return value or parameter
    <span style='color:Brown;'><b>$0</b></span>!=NULL
* '''init_code'''/'''final_code''' - Code that should be invoked before/after function call
    /*call the start() method on the associated parameter*/
    <span style='color:Brown;'><b>$0</b></span>->start();

* '''global_code''' - Declarations of auxiliary functions and global variables, header includes
    <span style='color:Green;'>#include <QWidgetAction></span>
    QWidgetAction* create_QWidgetAction()
    {
        QWidgetAction* Obj = new QWidgetAction(<span style='color:Brown;'><b>$(QWidget*)</b></span>);
        Obj->setDefaultWidget(<span style='color:Brown;'><b>$(QWidget*)</b></span>);
        return Obj;
    }
* '''libs''' - List of external shared objects used by this type. Corresponding external header files should be included in the '''global_code''' section
* '''kind''' - Kind of the specialized type:
** '''''normal''''' - This specialized type should be manually associated with the parameters or return values of suitable interfaces
** '''''common_param''''' - This specialized type will be automatically associated with the parameters of all suitable interfaces
** '''''common_retval''''' - This specialized type will be automatically associated with the return values of all suitable interfaces
** '''''env''''' - This kind of specialized type was introduced for setting up correct environment for the interfaces. The code of this specialized<br>type will be added once at the beginning or at the end of main() function in the test for manually associated interface
** '''''common_env''''' - This kind of specialized type is the same as '''''env''''', but will be automatically associated with all library interfaces

== Associating with Interfaces ==
Specialized Types should be associated with the return values or parameters of some library interfaces. Base type of the specialized type should be the same as base type of return value or parameter. For example, specialized type with data_type=''int*'' can be associated with any parameter that has ''int'' as the base type like ''int'', ''int**'', ''int&*'' and others (it is a so-called ''family of data types'' - collection of types that have the same base type).

== Writing Specialized Types ==
Specialized Type has XML-like structure (you can skip any section if it is not needed):
  <span style='color:Blue;'><spec_type></span>
  
      <span style='color:Green;'><kind></span>
          &lt;!-- Kind of the specialized type.
               Select it from the following list:
                 normal
                 common_param
                 common_retval
                 env
                 common_env --&gt;
      <span style='color:Green;'></kind></span>
  
      <span style='color:Green;'><data_type></span>
          &lt;!-- Name of the corresponding real data type, one per line.
               You can specify several data types if kind is 'common_param'
               or 'common_retval', one per line.
               This section is not used if kind is 'env' or 'common_env' --&gt;
      <span style='color:Green;'></data_type></span>
      
      <span style='color:Green;'><value></span>
          &lt;!-- Value for initialization (true, 1.0, \"string\", ...) --&gt;
      <span style='color:Green;'></value></span>
      
      <span style='color:Green;'><pre_condition></span>
          &lt;!-- Precondition on associated function parameter.
                 Example: $0!=NULL --&gt;
      <span style='color:Green;'></pre_condition></span>
      
      <span style='color:Green;'><post_condition></span>
          &lt;!-- Postcondition on associated function return value or parameter.
                 Example: $0!=NULL && $obj.style()==Qt::DotLine --&gt;
      <span style='color:Green;'></post_condition></span>
      
      <span style='color:Green;'><init_code></span>
          &lt;!-- Code that should be invoked before function call.
                 Example: $0->start(); --&gt;
      <span style='color:Green;'></init_code></span>
      
      <span style='color:Green;'><final_code></span>
          &lt;!-- Code that should be invoked after function call
                 Example: $0->end(); --&gt;
      <span style='color:Green;'></final_code></span>
      
      <span style='color:Green;'><global_code></span>
          &lt;!-- Declarations of auxiliary functions and global variables, header includes --&gt;
      <span style='color:Green;'></global_code></span>
      
      <span style='color:Green;'><associating></span>
          <span style='color:Purple;'><interfaces></span>
              &lt;!-- List of interfaces (mangled/symbol names in C++)
                   that will be associated with the specialized type, one per line --&gt;
          <span style='color:Purple;'></interfaces></span>
          
          <span style='color:Purple;'><except></span>
              &lt;!-- List of interfaces (mangled/symbol names in C++)
                   that will not be associated with the specialized type, one per line.
                   This section is used if kind is 'common_env', 'common_param' or 'common_return' --&gt;
          <span style='color:Purple;'></except></span>
          
          <span style='color:Purple;'><links></span>
              &lt;!-- Associations with the return value, parameters or/and object, one per line:
                     param1
                     param2
                      ...
                     object
                     retval --&gt;
          <span style='color:Purple;'></links></span>
          
          <span style='color:Purple;'><param_name></span>
              &lt;!-- Associations with the parameters by name, one per line:
                     param_name1
                     param_name2
                     param_name3
                      ...
                          --&gt;
          <span style='color:Purple;'></param_name></span>
      <span style='color:Green;'></associating></span>
      
      <span style='color:Green;'><associating></span>
          &lt;!-- Other associations --&gt;
      <span style='color:Green;'></associating></span>
      
      <span style='color:Green;'><name></span>
          &lt;!-- Name of the specialized type --&gt;
      <span style='color:Green;'></name></span>
      
      <span style='color:Green;'><libs></span>
          &lt;!-- External shared objects, one per line.
               If spectype contains call of the functions from
               some external shared objects then these objects
               should be listed here. Corresponding external
               header files should be included in global_code --&gt;
      <span style='color:Green;'></libs></span>
      
  <span style='color:Blue;'></spec_type></span>

== Writing Collection of Specialized Types ==
You can unite several specialized types into collection(s):

  <span style='color:Red;'><collection></span>
  
      <span style='color:Blue;'><spec_type></span>
          &lt;!-- Specialized Type №1 --&gt;
      <span style='color:Blue;'></spec_type></span>
      
      <span style='color:Blue;'><spec_type></span>
          &lt;!-- Specialized Type №2 --&gt;
      <span style='color:Blue;'></spec_type></span>
      
         ...
      
  <span style='color:Red;'></collection></span>
  
  <span style='color:Red;'><collection></span>
      &lt;!-- Other Collection --&gt;
  <span style='color:Red;'></collection></span>
 
The file containing collection(s) of specialized types can be provided to the [[API Sanity Checker]] by the [[API_Sanity_Checker_Options|-specialized-types]] ([[API_Sanity_Checker_Options|-st]]) option:<br/>
&nbsp;&nbsp;<code style="border: dashed 1px gray; background-color: #f0f0f0;">&nbsp;api-sanity-checker -specialized-types ''SPECTYPES.xml'' -gen -build -run&nbsp;</code>

== Using Test Data ==
Test data (special files needed by tests) should be created in some directory before generating tests. Path to that directory should be provided to [[API Sanity Checker]] by the [[API_Sanity_Checker_Options|-test-data]] ([[API_Sanity_Checker_Options|-td]]) option:<br/>
&nbsp;&nbsp;<code style="border: dashed 1px gray; background-color: #f0f0f0;">&nbsp;api-sanity-checker -test-data ''DIR'' -specialized-types ''SPECTYPES.xml'' -gen -build -run&nbsp;</code>

For accessing test data files in the attributes of specialized types you should use TEST_DATA_PATH("file") construction. Test generator will copy specified file to the local "testdata/" directory and replace TEST_DATA_PATH("file") with the "testdata/file" in the generated code.
    QSound* create_QSound()
    {
        QSound* Obj = new QSound(<span style='color:Brown;'><b>TEST_DATA_PATH</b></span>("SoundFile.wav"), NULL);
        Obj->setLoops(5);
        return Obj;
    }

== Examples ==
* Setting up environment for all interfaces and correct initialization for parameters of type '''GObject*''' in the '''ATK''' library:
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          common_env
      <span style='color:Green;'></kind></span>
  
      <span style='color:Green;'><init_code></span>
          g_type_init();
      <span style='color:Green;'></init_code></span>
  <span style='color:Blue;'></spec_type></span>
  
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          common_param
      <span style='color:Green;'></kind></span>
  
      <span style='color:Green;'><data_type></span>
          GObject*
      <span style='color:Green;'></data_type></span>
     
      <span style='color:Green;'><value></span>
          g_object_new (G_TYPE_OBJECT, NULL)
      <span style='color:Green;'></value></span>
     
      <span style='color:Green;'><global_code></span>
          #include <glib.h>
      <span style='color:Green;'></global_code></span>
  <span style='color:Blue;'></spec_type></span>

* Correct initialization for all parameters of type '''xmlListPtr''' in the '''libxml2''' library:
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          common_param
      <span style='color:Green;'></kind></span>
  
      <span style='color:Green;'><data_type></span>
          xmlListPtr
      <span style='color:Green;'></data_type></span>
     
      <span style='color:Green;'><value></span>
          create_filled_list()
      <span style='color:Green;'></value></span>
     
      <span style='color:Green;'><constraint></span>
          $0!=NULL
      <span style='color:Green;'></constraint></span>
     
      <span style='color:Green;'><global_code></span>
          xmlListPtr create_filled_list()
          {
              xmlListPtr l = <span style='color:Brown;'><b>$[xmlListCreate]</b></span>;
              int num = 100;
              xmlListPushBack(l, &num);
              return l;
          }
      <span style='color:Green;'></global_code></span>
  <span style='color:Blue;'></spec_type></span>

* Correct initialization for the 1st parameter of interface '''xmlListAppend(xmlListPtr l, void* data)''' from '''libxml2''' library:
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          normal
      <span style='color:Green;'></kind></span>
      
      <span style='color:Green;'><data_type></span>
          xmlListPtr
      <span style='color:Green;'></data_type></span>
      
      <span style='color:Green;'><value></span>
          create_filled_list()
      <span style='color:Green;'></value></span>
  
      <span style='color:Green;'><global_code></span>
          xmlListPtr create_filled_list()
          {
              xmlListPtr l = <span style='color:Brown;'><b>$[xmlListCreate]</b></span>;
              int num = 100;
              xmlListPushBack(l, &num);
              return l;
          }
      <span style='color:Green;'></global_code></span>
      
      <span style='color:Green;'><associating></span>
          <span style='color:Purple;'><interfaces></span>
              xmlListAppend
          <span style='color:Purple;'></interfaces></span>
        
          <span style='color:Purple;'><links></span>
              param1
          <span style='color:Purple;'></links></span>
      <span style='color:Green;'></associating></span>
  <span style='color:Blue;'></spec_type></span>

* Setting up environment for all interfaces from the '''QtCore''' library:
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          common_env
      <span style='color:Green;'></kind></span>
  
      <span style='color:Green;'><global_code></span>
          #include<QApplication>
          #include<QTimer>
      <span style='color:Green;'></global_code></span>
  
      <span style='color:Green;'><init_code></span>
          #ifdef Q_WS_X11
            bool useGUI = getenv( "DISPLAY" ) != 0;
          #else
            bool useGUI = TRUE;
          #endif
          QApplication* app = new QApplication(argc, argv, useGUI);
      <span style='color:Green;'></init_code></span>
  
      <span style='color:Green;'><final_code></span>
          QTimer::singleShot(100, app, SLOT(quit()));
          app->exec();
      <span style='color:Green;'></final_code></span>
  <span style='color:Blue;'></spec_type></span>

* Setting up environment for all interfaces from the '''Gtk+''' library:
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          common_env
      <span style='color:Green;'></kind></span>
  
      <span style='color:Green;'><init_code></span>
          gtk_init(&argc, &argv);
      <span style='color:Green;'></init_code></span>
  
      <span style='color:Green;'><final_code></span>
         gtk_timeout_add(100, &main_loop_quit, NULL);
         gtk_main();
      <span style='color:Green;'></final_code></span>
  
      <span style='color:Green;'><global_code></span>
          #include <gtk.h>
          gboolean main_loop_quit(gpointer data)
          {
              gtk_main_quit();
              return FALSE;
          }
      <span style='color:Green;'></global_code></span>
  
      <span style='color:Green;'><associating></span>
          <span style='color:Purple;'><except></span>
              gtk_init
              gtk_init_check
              gtk_parse_args
              gdk_init
              gdk_init_check
              gdk_parse_args
              gtk_test_init
          <span style='color:Purple;'></except></span>
      <span style='color:Green;'></associating></span>
  <span style='color:Blue;'></spec_type></span>

* Using test data for initializing all parameters of type '''xmlTextReaderPtr''' in the '''libxml2''' library:
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          common_param
      <span style='color:Green;'></kind></span>
      
      <span style='color:Green;'><data_type></span>
          xmlTextReaderPtr
      <span style='color:Green;'></data_type></span>
      
      <span style='color:Green;'><value></span>
          create_reader()
      <span style='color:Green;'></value></span>
  
      <span style='color:Green;'><global_code></span>
          xmlTextReaderPtr create_reader(int n)
          {
              xmlTextReaderPtr reader = xmlReaderForFile(<span style='color:Brown;'><b>TEST_DATA_PATH</b></span>("file.xml"), NULL, 0);
              int i;
              for(i=0; i<n; i+=1)
              {
                  xmlTextReaderRead(reader);
              }
              return reader;
          }
      <span style='color:Green;'></global_code></span>
  <span style='color:Blue;'></spec_type></span>

* Checking the return value of interface '''xmlLinkGetData(xmlLinkPtr lk)''' from the '''libxml2''' library:
  <span style='color:Blue;'><spec_type></span>
      <span style='color:Green;'><kind></span>
          normal
      <span style='color:Green;'></kind></span>
  
      <span style='color:Green;'><data_type></span>
          void*
      <span style='color:Green;'></data_type></span>
  
      <span style='color:Green;'><constraint></span>
          $0!=NULL
      <span style='color:Green;'></constraint></span>
      
      <span style='color:Green;'><associating></span>
          <span style='color:Purple;'><interfaces></span>
              xmlLinkGetData
          <span style='color:Purple;'></interfaces></span>
        
          <span style='color:Purple;'><links></span>
              retval
          <span style='color:Purple;'></links></span>
      <span style='color:Green;'></associating></span>
  <span style='color:Blue;'></spec_type></span>