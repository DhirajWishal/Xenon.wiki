Shader builder is a C++ API which can be used to build shaders at runtime.

### Example
The following C++ code
```c++
void buildShader()
{
    class UserData final : public Xenon::ShaderBuilder::Buffer<UserData>
    {
    public:
        explicit UserData(Xenon::ShaderBuilder::AssemblyStorage& storage, uint32_t set, uint32_t binding)
                : Buffer<UserData>(storage, set, binding, &UserData::m_Scale, &UserData::m_Translation) {}

        glm::vec2 m_Scale;
        glm::vec2 m_Translation;
    };

    Xenon::ShaderBuilder::VertexShader builder;
    const auto inPos = builder.createInput<glm::vec2>(0);
    const auto inUV = builder.createInput<glm::vec2>(11);
    const auto inColor = builder.createInput<glm::vec4>(3);

    auto outUV = builder.createOutput<glm::vec2>(0);
    auto outColor = builder.createOutput<glm::vec4>(1);

    auto buffer = builder.createBuffer<UserData>(0, 0);

    auto function2 = builder.createFunction(std::function([](Xenon::ShaderBuilder::VertexShader& builder, Xenon::ShaderBuilder::Function<glm::vec2, glm::vec2>& function, Xenon::ShaderBuilder::Parameter<glm::vec2> val)
        {
            auto variable = function.createVariable<glm::vec2>();
            variable = val;
            function.exit(variable);
        }
    ));

    auto function = builder.createFunction(std::function([&buffer, &inPos, &inUV, &inColor, &outUV, &outColor, &function2](Xenon::ShaderBuilder::VertexShader& builder, Xenon::ShaderBuilder::Function<void>& function)
        {
            auto scale = buffer.access(&UserData::m_Scale);
            auto translation = buffer.access(&UserData::m_Translation);

            float val = 1.0f;
            const auto result = builder.createVariable<glm::vec2>(1.0f, val);

            outUV = function2(inUV);
            outColor = inColor;
            auto temp = function.createVariable<glm::vec4>();

            // Next is to do OpCompositeConstruct

            builder.gl_PerVertex.access(&Xenon::ShaderBuilder::PerVertexStruct::gl_Position) = temp;
        }
    ));
    
    builder.addEntryPoint("main", function, inPos, inUV, inColor, outUV, outColor, buffer, builder.gl_PerVertex/*.gl_Position*/);
}
```
produces the following GLSL code
```glsl
#version 450

layout (location = 0) in vec2 inPos;
layout (location = 11) in vec2 inUV;
layout (location = 3) in vec4 inColor;

layout (set = 0, binding = 0) uniform UserData {
    vec2 scale;
    vec2 translate;
} userData;

layout (location = 0) out vec2 outUV;
layout (location = 1) out vec4 outColor;

out gl_PerVertex 
{
    vec4 gl_Position;   
};

vec2 _generated(vec2 val)
{
    vec2 variable;
    variable = val;
    return variable;
}

void main() 
{
    outUV = _generated(inUV);
    outColor = inColor;
    vec4 temp = vec4(0);
        
    gl_Position = temp;
}
```