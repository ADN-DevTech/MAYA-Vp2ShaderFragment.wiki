Blog post page

# Create shader fragments as input for stock shader and other shaders

Shader fragment was introduced into Maya years ago, it is very useful for creating and extending shader features of Maya. It can be used for creating input or output for existing hardware shaders. I am going explain how it works with two samples in our devkit.

The first sample is VP2BlinnShader, it uses blinn stock shader as hardware shader. The another one is fileTexture, it uses shader fragment to implement a fileTexture node. 

Our goal is to create a VP2BlinnTextureShader, which accepts an image as input for blinn stock shader. 

[[image/ShaderBrief.png]]



