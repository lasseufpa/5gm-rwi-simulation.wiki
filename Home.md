# Welcome to the 5gm-rwi-simulation wiki!

See the MiscDocs Wiki for information about the receivers.

## How to change the project via GUI and make sure the modifications are used

When using InSite GUI (in a preparation for their command line softwares calcprop and wibatch), whenever you save the project within the GUI, it saves a corresponding XML file, located in your project directory. 

The name of this XML will be in the format: ProjectName.StudyAreaName.xml. 
For example, if the GUI project is model.setup and the study area is called "study", then the XML is named: model.study.xml

An example of running the wibatch.exe command is as follows (from InSite Reference Manual):

``"C:\Program Files\Remcom\Wireless InSite 3.1.0 \bin\calc\wibatch.exe" −f model.study.xml −out outputFolder ``

When using the GUI, this directory is created as a subfolder of the project file location, with the name of the study area.

Our rwi-simulation code will take this model.study.xml and modify it, generating another XML file to be used as input to InSite. This is done also with other files to generate e.g. the file random-line.object and others (look at your config.py file).

Some of the files that are **inputs**: model.study.xml and model.txrx

Obs: the file seems it is not used:
`
base_object_file_name = os.path.join(base_insite_project_path, "model.object")
`


So, in summary, after making a modification using the GUI, you need to get the new XML and make sure it is being used by rwi-simulation to generate the actual XML that is adopted.

Note that a similar copy + modify process applies also to changes in Tx / Rx pairs, etc. Assuming you changed the antennas of a Tx using the GUI. When you save, this change will be written in model.txrx for example (assuming model.setup is the GUI project). You need to provide model.txrx in config.py to properly generate the used files.

Below are some of the folders and files of interest, from a config.py:
`
setup_path = os.path.join(base_insite_project_path, 'model.setup')
setup_path = setup_path.replace(' ', '\ ') #deal with paths with blank spaces
base_x3d_xml_path = os.path.join(base_insite_project_path, 'model.Study.xml')
paths_file_name = 'model.paths.t001_01.r002.p2m'
simulation_info_file_name = 'wri-simulation.info'
base_object_file_name = os.path.join(base_insite_project_path, "base.object")
dst_object_file_name = os.path.join(base_insite_project_path, "random-line.object")
base_txrx_file_name = os.path.join(base_insite_project_path, "base.object")
dst_txrx_file_name = os.path.join(base_insite_project_path, 'model.txrx')
dst_x3d_txrx_xpath = ("./Job/Scene/Scene/TxRxSetList/TxRxSetList/TxRxSet/PointSet/OutputID/Integer[@Value='2']" +
                      "/../../ControlPoints/ProjectedPointList")
dst_x3d_xml_path = os.path.join(base_insite_project_path, 'gen.Study.xml')
`