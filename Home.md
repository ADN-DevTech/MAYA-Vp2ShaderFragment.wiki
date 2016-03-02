Blog post page

# Create shader fragments as input for stock shader and other shaders

Shader fragment was introduced into Maya years ago, it is very useful for creating and extending shader features of Maya. It can be used for creating input or output for existing hardware shaders. I am going explain how it works with two samples in our devkit.

The first sample is VP2BlinnShader, it uses blinn stock shader as hardware shader. The another one is fileTexture, it uses shader fragment to implement a fileTexture node. 

Our goal is to create a VP2BlinnTextureShader, which accepts an image as input for blinn stock shader. 

[[https://github.com/iamsleepy/Vp2ShaderFragment/blob/master/image/ShaderBrief.png|alt=Brief]]

We can use MShaderInstance::addInputFragment and MShaderInstnace::addOutputFragment to add an input or output shader fragment.

First, we need to get parameters of blinn stock shader to find the the parameter we need. We can use MShaderInstance::parameterList and MShaderInstance::parameterType to get parameters and their types. To add a texture for blinn stock shader, diffuseColor is the one we need. It is float4. So, we are going to add our fragment shader as input of diffuseColor.

Then, we are going to create a fragment shader. We could reuse the shader fragment in the fileTexture

	void initializeFragmentShaders()
	{
			static const MString sFragmentName("fileTexturePluginFragment");
			static const char* sFragmentBody =
				"<fragment uiName=\"fileTexturePluginFragment\" name=\"fileTexturePluginFragment\" type=\"plumbing\" class=\"ShadeFragment\" version=\"1.0\">"
				"	<description><![CDATA[Simple file texture fragment]]></description>"
				"	<properties>"
				"		<float2 name=\"uvCoord\" semantic=\"mayaUvCoordSemantic\" flags=\"varyingInputParam\" />"
				"		<texture2 name=\"map\" />"
				"		<sampler name=\"textureSampler\" />"
				"	</properties>"
				"	<values>"
				"	</values>"
				"	<outputs>"
				"		<float4 name=\"output\" />"
				"	</outputs>"
				"	<implementation>"
				"	<implementation render=\"OGSRenderer\" language=\"Cg\" lang_version=\"2.100000\">"
				"		<function_name val=\"fileTexturePluginFragment\" />"
				"		<source><![CDATA["
				"float4 fileTexturePluginFragment(float2 uv, texture2D map, sampler2D mapSampler) \n"
				"{ \n"
				"	uv -= floor(uv); \n"
				"	uv.y = 1.0f - uv.y; \n"
				"	float4 color = tex2D(mapSampler, uv); \n"
				"	return color.rgba; \n"
				"} \n]]>"
				"		</source>"
				"	</implementation>"
				"	<implementation render=\"OGSRenderer\" language=\"HLSL\" lang_version=\"11.000000\">"
				"		<function_name val=\"fileTexturePluginFragment\" />"
				"		<source><![CDATA["
				"float4 fileTexturePluginFragment(float2 uv, Texture2D map, sampler mapSampler) \n"
				"{ \n"
				"	uv -= floor(uv); \n"
				"	uv.y = 1.0f - uv.y; \n"
				"	float4 color = map.Sample(mapSampler, uv); \n"
				"	return color.rgba; \n"
				"} \n]]>"
				"		</source>"
				"	</implementation>"
				"	<implementation render=\"OGSRenderer\" language=\"GLSL\" lang_version=\"3.0\">"
				"		<function_name val=\"fileTexturePluginFragment\" />"
				"		<source><![CDATA["
				"float4 fileTexturePluginFragment(vec2 uv, sampler2D mapSampler) \n"
				"{ \n"
				"	uv -= floor(uv); \n"
				"	uv.y = 1.0f - uv.y; \n"
				"	vec4 color = texture(mapSampler, uv); \n"
				"	return color.rgba; \n"
				"} \n]]>"
				"		</source>"
				"	</implementation>"
				"	</implementation>"
				"</fragment>";
			// Register fragments with the manager if needed
			//
			MHWRender::MRenderer* theRenderer = MHWRender::MRenderer::theRenderer();
			if (theRenderer)
			{
				MHWRender::MFragmentManager* fragmentMgr =
					theRenderer->getFragmentManager();
				if (fragmentMgr)
				{
					// Add fragments if needed
					bool fragAdded = fragmentMgr->hasFragment(sFragmentName);					
					if (!fragAdded)
					{
						fragAdded = (sFragmentName == fragmentMgr->addShadeFragmentFromBuffer(sFragmentBody, false));
					}				
					if (fragAdded)
					{
						fFragmentName = sFragmentName;
						TRACE_API_CALLS("Added Fragment");
					}
				}
			}
		}

The first two lines are creating a shader fragment called fileTexturePluginFragment, and defining the body of the fragment. In the fragment body, we define it as a ShadeFragment with three input parameters: uvCoords of float2, texture of map and textureSampler of sampler.

For uvCoords, we can let Maya provide this input. So we define it as mayaUvCoordSemantic and varying. For more details about maya semantics, please check "Varying Parameters and System Parameters" section in this document.