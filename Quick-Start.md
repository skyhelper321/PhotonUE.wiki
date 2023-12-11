# Quick Start
  Unreal Engine4 で PhotonCloud ゲームを作成する方法 -マルチプラットフォームとクロスプレイ-  
[プラグインを入手](https://www.unrealengine.com/marketplace/en-US/product/photon-cloud-api-by-xixgames)<br><br>
  
## Download
[デモ](https://github.com/juaxix/photon_api_ue4_sample) をコンパイルするには、プラグインを購入してダウンロードする必要があります。<br><br>
  
## Install
### Step one
- ランチャーからエンジンのバージョンをインストールしている場合は、次のステップに進んでください。

- カスタムコピーを持っている場合： pluginsフォルダ（engineまたはproject）にプラグインをコピーするだけです。<br><br>

**サンプルフォルダを取得する:** [from github](https://github.com/juaxix/photon_api_ue4_sample):<br>
`git clone https://github.com/juaxix/photon_api_ue4_sample.git`<br><br><br>

### Step two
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


### Step three
サンプル・プロジェクトをベースにして始める方法 [[link](https://docs.google.com/document/d/16QgawliF4B5EML_OU-ib5F5V9EeqPJkd6tnAE2layzs/edit?usp=sharing)]

https://github.com/skyhelper321/PhotonUE/wiki/Photon-Cloud-API

### Code
[photon_api_ue4_sample](https://github.com/juaxix/photon_api_ue4_sample) は、マルチプレイヤーゲームの基本例として使用されています。ストアにあるプラグインを使用して、アンリアル エディタ経由で [独自のバージョンをビルド](https://github.com/juaxix/photon_api_ue4_sample) することができます。これは、ゲーム プロジェクトからプラグインのコードにアクセスする方法の例です。

役に立つヒント:
プロジェクトのC++コードからプラグインを使用することができます。


YourProject.Build+
```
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
```										
C++ Game Mode example
```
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
```

YourGameModeBase.cpp
```
#include "YourGameModeBase.h"
#include "PhotonCloudAPIBPLibrary.h"
#include "PhotonCloud.h"

AYourGameModeBase::AYourGameModeBase(const FObjectInitializer & ObjectInitializer) : Super(ObjectInitializer)
{
  bUseSeamlessTravel = true;
}

//レベル変更時に破壊されるのを防ぐため、Photon Cloud Mediator Actorをここに追加する必要がある。
void AYourGameModeBase::GetSeamlessTravelActorList(bool bToTransition, TArray& ActorList)
{
  AActor* mediator = UPhotonCloudAPIBPLibrary::GetPhotonCloud();
  if (IsValid(mediator)) ActorList.Emplace(mediator);
}
```
### Callouts
このプラグインに関連するプロジェクトで何か特別なものが必要な場合は[contact me](http://www.xixgames.com/contact) :).

### Bug finder
もしプラグインのバグを見つけたら、[issues page](https://github.com/juaxix/photon_api_ue4_sample/issues) に報告してください！







































































































































































































































































































































































