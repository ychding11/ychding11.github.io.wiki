- relation between Primitive Component, static mesh, mesh batch ?
- UE uses View Frustum culling and Hardware Occlusion Queries (Dynamic Occlusion) by default for any project
  - draw distance culling is set in actor level. you can set a minimum and maximum draw distance from the camera (in Unreal Units) for which this Actor should be rendered.

- This [post](https://www.orfeasel.com/using-delegates/) gives a brief introduce(basic ideas) to **delegates** in UE4.
- static mesh draw list in **FScene**.  order of executing the draw list. when a stataic mesh in more than one list, VB and IB is shared ?
```
	/** hit proxy draw list (includes both opaque and translucent objects) */
	TStaticMeshDrawList<FHitProxyDrawingPolicy> HitProxyDrawList;

	/** hit proxy draw list, with only opaque objects */
	TStaticMeshDrawList<FHitProxyDrawingPolicy> HitProxyDrawList_OpaqueOnly;

	/** draw list for motion blur velocities */
	TStaticMeshDrawList<FVelocityDrawingPolicy> VelocityDrawList;

	/** Draw list used for rendering whole scene shadow depths. */
	TStaticMeshDrawList<FShadowDepthDrawingPolicy<false> > WholeSceneShadowDepthDrawList;

	/** Draw list used for rendering whole scene reflective shadow maps.  */
	TStaticMeshDrawList<FShadowDepthDrawingPolicy<true> > WholeSceneReflectiveShadowMapDrawList;
```

* void FScene::AddPrimitive(UPrimitiveComponent* Primitive) create **FPrimitiveSceneProxy FPrimitiveSceneInfo** . Send 
 commands **CreateRenderThreadResourcesCommand AddPrimitiveCommand** to Rendering Thread.
* FScene::AddPrimitiveSceneInfo_RenderThread(FRHICommandListImmediate& RHICmdList, FPrimitiveSceneInfo* PrimitiveSceneInfo)
* void FPrimitiveSceneInfo::AddToScene(FRHICommandListImmediate& RHICmdList, bool bUpdateStaticDrawLists, bool bAddToStaticDrawLists)
* void FPrimitiveSceneInfo::AddStaticMeshes(FRHICommandListImmediate& RHICmdList, bool bAddToStaticDrawLists) loop all static meshes in a Primitive Component and add it to static draw lists and StaticMeshes in FScene.
* void FStaticMesh::AddToDrawLists(FRHICommandListImmediate& RHICmdList, FScene* Scene) add static mesh into different static mesh draw lists in FScene by different **Drawing Policy Factories** .
* void FShadowDepthDrawingPolicyFactory::AddStaticMesh(FScene* Scene,FStaticMesh* StaticMesh)
* Scene->WholeSceneShadowDepthDrawList.AddMesh(...) add static mesh into certain static draw list in FScene.

- Depth Priority Group 

## Temp record
- LibraryBuilder.cpp::wmain()
- int SaveOGSFragmentsLibrary( const wchar_t* filename )
- bool FragmentsLibrary::InitFragmentLibrary()
- bool InitVisualEffectsInLibrary()
- static bool InitShaderFileContainer() 

--- 

- bool ScriptInterpreter::RenderFragment(AFragment* sceneEffect) dispatch render work to corresponding Fragment by Fragment type.
- bool ScriptFragment::Render( ScriptInterpreter* interp )  iterate all commands in Script Fragment and execute one by one.  `(*(mCommandMap[ pCmd->InternalID() ]))( pCmd, interp );` each command has one corresponding call back function.
