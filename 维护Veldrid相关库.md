因为官方Veldrid库更新停滞，对Veldrid的修复和对各平台的适配需要使用自己的nuget包进行及时更新。

以下为需要更新的包列表：

- ppy分支：其对OenGLES，Metal，D3D11有修复和优化，我在[build_for_maui_ios](https://github.com/xtuzy/veldrid.maui/tree/build_for_maui_ios)分支对其进行跟踪，其中也会包含我对其为适配MAUI的View的修复。生成的包有：
    - Yang.Veldrid.Maui.iOS
    - Yang.Veldrid.Maui.MetalBindings
    - Yang.Veldrid.Maui.OpenGLBindings
- 我的maui分支：对Vulkan有内存优化，以及适配MAUI。生成的包有：
    - [Veldrid.Maui](https://www.nuget.org/packages/Veldrid.Maui/)
    - Yang.Veldrid.VK
    - [Veldrid.Maui.SPIRV](https://www.nuget.org/packages/Veldrid.Maui.SPIRV/)
    - [Veldrid.Maui.NativeLibraryLoader](https://www.nuget.org/packages/Veldrid.Maui.NativeLibraryLoader/)
    - [Veldrid.VK.MauiNativeAsset](https://www.nuget.org/packages/Veldrid.VK.MauiNativeAsset/)
        - [Veldrid.VK.iOSNativeAsset](https://www.nuget.org/packages/Veldrid.VK.iOSNativeAsset/)
        - [Veldrid.VK.MacCatalystNativeAsset](https://www.nuget.org/packages/Veldrid.VK.MacCatalystNativeAsset/)
## 版本
要保证dll能覆盖官方dll，需要dll的版本大于官方的，其与csproj中设置的AssemblyVersion或Version相关。
根据官方包的版本的发布规律, 确保最后数字或者小版本数字是官方包版本的10倍, 以此确保在一个大版本周期内能覆盖官方包
例如
- 官方Veldrid为4.9.0，我的是4.9.10
- 官方VK为1.0.25，我的是1.0.250
## 发布
发布包时，当前未在csproj中设置包名的请勿再修改，请使用如`dotnet pack -c Release Vk.csproj -p:PackageID=Yang.Veldrid.VK` 这样的命令修正包名
