# Shader Coding

Celeste effects use shaders written in HLSL (this is quite different than GLSL). To get an idea on how to lay out a basic shader, please check the example shaders provided in the repo (.fx files).

Some Resources:

[HLSL Resource] (https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl)

[Shader that swaps color components around](https://github.com/lordseanington/ShaderHelper/blob/main/TestEffect.fx)

[Shader that shifts colors over time] (https://github.com/lordseanington/ShaderHelper/blob/main/TestEffect2.fx)

[Grayscale Shader](https://github.com/lordseanington/ShaderHelper/blob/main/GrayscaleEffect.fx)


# Shader Manager

ShaderHelper uses an abstract shader manager thats used to draw objects with shaders and provide them with parameters.
Shader parameters are variables provided to the shaders by the program. 

[Abstract Effect Manager](https://github.com/lordseanington/ShaderHelper/blob/main/IEffectManager.cs)

[Default Effect Manager](https://github.com/lordseanington/ShaderHelper/blob/main/DefaultEffectManager.cs)

The default effect manager provides two parameters by default:

`
uniform float Time; //current engine time, in seconds
uniform float DeltaTime; //current engine delta time, in seconds
`

Feel free to create your own effect manager as needed.

# Compiling Shaders

HLSL shaders are usually compiled with tools like [FXC](https://docs.microsoft.com/en-us/windows/win32/direct3dtools/fxc), however shaders made with a lot of tools are incompatible with Celeste. I've found that some tools will only work with either XNA or FNA only, as well.

To use shaders with ShaderHelper, compile them with [ShaderCompiler](https://github.com/lordseanington/ShaderCompiler).