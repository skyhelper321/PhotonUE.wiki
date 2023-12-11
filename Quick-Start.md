# Quick Start
  Unreal Engine4 で PhotonCloud ゲームを作成する方法 -マルチプラットフォームとクロスプレイ-  
[プラグインを入手](https://www.unrealengine.com/marketplace/en-US/product/photon-cloud-api-by-xixgames)<br><br>
  
## Download
[デモ](https://github.com/juaxix/photon_api_ue4_sample) をコンパイルするには、プラグインを購入してダウンロードする必要があります。<br><br>
  
## インストールとサンプルプロジェクトのダウンロード
### ステップ1
- ランチャーからエンジンのバージョンをインストールしている場合は、次のステップに進んでください。

- カスタムコピーを持っている場合： pluginsフォルダ（engineまたはproject）にプラグインをコピーするだけです。<br><br>

**サンプルフォルダを取得する:** [from github](https://github.com/juaxix/photon_api_ue4_sample):<br>
`git clone https://github.com/juaxix/photon_api_ue4_sample.git`<br><br><br>

### ステップ2
[Photon Cloud Dashboard.](https://dashboard.photonengine.com/en-US/publiccloud)からアプリのデータを取得します。 次に、アンリアル エディタ 4 でプロジェクトを開きます。

**プロジェクト設定の photon config をチェック**
- Server Address (cloud or self-hosted)
- AppID. (from the [dashboard](https://dashboard.photonengine.com/en-US/publiccloud))
- App Version
- Auto Lobby Stats (gets info from lobby on join)
- Auto Join Lobby (joins lobby when connected)
- Use Alternative Ports (Instead of using 5055 to 5058, the ports start at 27000).
- Connection Protocol.
  - TCP/IP
  - UDP
- Region Selection Mode.
  - Default
  - Select
  - Best
- Region name: for selection mode
- Groups: separate the network inside the same room<br><br>


### ステップ3
サンプル・プロジェクトをベースにして始める方法 [[link](https://docs.google.com/document/d/16QgawliF4B5EML_OU-ib5F5V9EeqPJkd6tnAE2layzs/edit?usp=sharing)]

Code
[photon_api_ue4_sample](https://github.com/juaxix/photon_api_ue4_sample) is used as the basic example of a multiplayer game. You can [build your own version](https://github.com/juaxix/photon_api_ue4_sample) via Unreal Editor using the plugin from the store. This is an example of how to access the code of the plugin from a game project.

Useful Tip:
You can use the plugin from C++ code in your project.

YourProject.Build+
using System;
using UnrealBuildTool;

public class YourProject : ModuleRules
{
	public YourProject(ReadOnlyTargetRules Target) : base(Target)
	{
		PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

		PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore", "PhotonCloudAPI" }); //be sure you use this lines
		PrivateIncludePathModuleNames.AddRange(new string[] { "PhotonCloudAPI" });
		PublicIncludePaths.AddRange(new string[] { "../Plugins/PhotonCloudAPI/Source/PhotonCloudAPI/Public" });
	}
}
										
C++ Game Mode example
YourGameModeBase.h

#pragma once

#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "YourGameModeBase.generated.h"

/**
 * Example of Game Mode with the ability of adding the current PhotonCloudAPI Actor in the seamlessTravelActor list to remain when the level changes.
 */
UCLASS()
class ROLLINGPHOTONCLOUD_API AYourGameModeBase : public AGameModeBase
{
  GENERATED_BODY()

  AYourGameModeBase(const FObjectInitializer & ObjectInitializer);
  
  void GetSeamlessTravelActorList(bool bToTransition, TArray& ActorList) override;
};

YourGameModeBase.cpp

#include "YourGameModeBase.h"
#include "PhotonCloudAPIBPLibrary.h"
#include "PhotonCloud.h"

AYourGameModeBase::AYourGameModeBase(const FObjectInitializer & ObjectInitializer) : Super(ObjectInitializer)
{
  bUseSeamlessTravel = true;
}

//You need to add here the Photon Cloud Mediator Actor to avoid it to be destroyed on level change
void AYourGameModeBase::GetSeamlessTravelActorList(bool bToTransition, TArray& ActorList)
{
  AActor* mediator = UPhotonCloudAPIBPLibrary::GetPhotonCloud();
  if (IsValid(mediator)) ActorList.Emplace(mediator);
}
Callouts
If you need something special for your project related to this plugin [contact me](http://www.xixgames.com/contact) :).

Bug finder
Please if you find any bug in the plugin, report it in the [issues page](https://github.com/juaxix/photon_api_ue4_sample/issues), together we will make a better API!







































































































































































































































































































































































