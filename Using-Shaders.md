# Loading Shaders

Shaders are expected to be in the Effects/ folder of a zip, as well as expected to have the file type of *.cso. ShaderHelper will automatically load these into a shader dictionary.


# Using Shader Triggers

Some triggers are provided for usage in ahorn, designed to add/clear shaders and change shader parameters.


## Add Effect Trigger

Adds an effect to be applied to the whole screen. It is added at the end of the list, so it is applied last.

The shader to add is under the "shader" attribute. It expects a list of comma separated shaders.

For example, to add a single shader named "Effects/grayscale.cso", you would put "grayscale" in as the shader name.

To add multiple, just put a comma between each shader name. For example, to add a the grayscale shader mentioned before and a shader named "Effects/dothing.cso", you would put "grayscale,dothing" to add them both.

## Clear Effect Trigger

Works just like AddEffectTrigger, but clears the list of shaders first. If no shader is specified for the shader name, it just clears all currently applied shaders.

## Set Effect Parameter Triggers

Changes a shaders parameter. These are really meant for minor changes to the shader, and not meant to be run often. If you need some other special functionality, you will need to create your own shader manager (you can inherit from the default shader manager if necessary).

Shader is the name of the shader to use (see above), key is the name of the parameter to change, and value is the value to set the parameter to.