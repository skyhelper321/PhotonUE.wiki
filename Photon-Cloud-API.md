# Photon Cloud API
Juan Belón作。2019-2022. アンリアル・エンジン 4.25+用のドキュメントです。

***
### Photon Cloud API プラグイン v1.6+ , 2.0 の使い方

The third person example is just a quick example of how to start: https://github.com/juaxix/photon_api_ue4_sample/tree/master/UE4_256。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/60033764-c4de-47fb-8f2b-ebc4b0912f91)


注意：サーバーがクラウド上にあり、UnrealサーバーではなくPhotonアプリサーバーであるため、通常はスタンドアロンモードでゲームを実行します。このエラーが表示された場合は、スタンドアロンに変更して再度実行してください。

Photonをスタンドアロンで使用する場合は、Photonをスタンドアロンで使用します。
 ( バックグラウンドでUEサーバーを作成することを意味するクライアントモードは利用できない)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/d4be1006-61a2-4cb3-a915-0e85aa161708)


**Unreal Online Subsystem versus Photon Cloud**

プロトタイプシステム（Onlinesubsystemを使用）のフローは以下の通りである。 -


1. ユーザーがアプリケーションを開くと、セッションを作成するか参加するかのメニューが表示される。このセッションを作成した場合、プレーヤーの数、部屋の名前、LAN/インターネットセッションかどうかを設定することができる。

> PhotonCloudプラグインでは、プラグインのUPhotonCloudObjectクラスを継承した独自のブループリントまたはC++クラスを作成し、プロジェクトのプラグイン環境設定-ブループリントで指定するだけです。ただし、4.25または4.26のバージョンが必要です。(4.24では、シーンに非推奨のアクタを使用する古いアプローチをまだ使用しています）。PhotonCloudObjectのapi -blueprint-ロジックでは、UnrealのOSSと同じことをするだけです。hudやウィジェットを作成し、地域やサーバーを選択して接続を作成し、ロビールームやゲームルームに参加します。Photonengine.comからPhotonServerを入手して自分のマシンで起動しない限り、Photon Serverとのインターネットセッションしか使用できません。

2. このセッションが作成されると、ホストはデフォルトのロビーマップに配置され、他のユーザーはIP経由で直接接続することで参加できる。すべてのプレイヤーはこのロビーマップに配置され、この状況はメインハブとして機能する。

> これは、デリゲートで行うもので、例えば『Among Us』のような待合室など、ルームに参加した時点でマップをロードすることができます。サブシステムはゲーム中常に存在し、接続はエンジンからのティックによって維持されます。プレーヤーをスポーンし、ルームに参加したときにプレーヤーのレプリケート（複製）を作成します（プロジェクトに例があります）。

3. これはもちろん、セッションを最初に作成したユーザーがクライアントに対するサーバー権限を持っていて、スポーンやマップ間のシームレスな移動（ロビーからゲームへ）などを処理していたことを意味します。

> PhotonCloudでは、サーバーの権限は異なり、あなたは自分のプレーヤープロパティしか変更できませんが、RPCを使用してアクターデータを送信し、プレーヤデータを送信する形で、他のクライアントにアクセスするために使用できるマスタープレーヤーがあります。これらのプロパティはサーバーにあるので、シームレスな移動は必要ありませんが、変数や他のマップで必要なものを持つ他のアクターには必要です。

4. ロビーから、ホストはグループをこれらの実際のワールドマップに移動させることができる（そしてロビーに戻る）。

> ロビールームとゲームルームの2種類があります。Photonに接続すると、自動的にロビールームに参加することができ、そこから利用可能なすべてのルームに問い合わせることができますが、ゲームルームを作成すると、プロパティを追加する必要があります。

例

[PhotonCloud for Unreal v1.6 - ゲームインスタンスサブシステムを使用。](https://www.youtube.com/watch?v=zlgJy8RT8Uk)

Playfabは、Photonと一緒に使用するのに適しています。

### Photon SDK Update

-必要な場合に限って行うか、プラグインのセットアップまでスキップしてください。-

プロジェクトのリファレンスは

https://github.com/juaxix/photon_api_ue4_sample

1.プロジェクトで使いたいPhoton sdksをすべてダウンロードしてください：
https://www.photonengine.com/en-US/sdks#realtime

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/cee63263-6611-4124-b5c9-41754b771b77)

2. SDKのファイルをプラグインのサードパーティPhotonディレクトリにコピーします。
インクルードファイル（.h）をコピーする。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/12372661-60ee-45c2-8e79-36bf58da3e7d)

Common-cpp、LoadBalancing-cpp、Photon-cppのそれぞれに移動する。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/0db7a0f9-bee6-49d5-a424-661503973227)

そして、そのincディレクトリを該当箇所にコピーする。
Plugins\PhotonCloudAPI\Source\ThirdParty\Photon\Common-cpp\ ,
LoadBalancing-cpp および Photon-cpp ディレクトリ

次のような構造になるかもしれない。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/86f057b3-af5d-4d57-8dbc-52eecce43ceb)

copy the libs files (*.lib)

各SDKの内容をコピーする
->[Common-cpp|Load-Balancing-cpp|Photon-cpp]->lib  directory to Plugins\PhotonCloudAPI\Source\ThirdParty\Photon\libs

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/cdf53dfd-7a28-4203-a6a0-4049ca541478)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/6901a2b3-da7c-487b-a0bd-0445eef5d5dc)

従って、最終的には次のような構造になる。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/a56593e5-93ee-40b5-a223-05ac6cfd8601)

3. UE4 ヘッダーとの非互換性を回避するために、Photon ヘッダーを修正します。

 3.1: 以下のファイルのすべての FLOAT を EG_FLOAT にリネームします（大文字と小文字を区別します）。

`- Photon/Common-cpp/inc/Enums/TypeCode.h (18 行目あたり)        `
        `- Photon/Common-cpp/inc/Helpers/ConfirmAllowed.h（46行目付近）`
        `- Photon/Common-cpp/inc/Helpers/ConfirmAllowedKey.h（73行目付近）`


 3.2. Left only this two precompiler checks in file
`        Photon/Common-cpp/inc/Helpers/TypeName.h around line 14`

`================================================`

`#if defined _CPPRTTI || defined __GXX_RTTI`

`================================================`

3.3. Android用にコンパイルしたい場合は、JStringテンプレートの定義をすべて削除してください（プラグインからJStringを照合したい場合は、自分で行う必要があります）：
`- File: Photon/Common-cpp/inc/JString.h`

 すべての関数（定義と実装！）についてコメントしよう：
`//---------
/*
template<typename Etype> JString operator+(const JString& Lsh, const Etype& Rsh);
template<typename Etype> JString operator+(const Etype& Lsh, const JString& Rsh);        template<typename Etype> bool operator==(const JString& Lsh, const Etype& Rsh);        template<typename Etype> bool operator==(const Etype& Lsh, const JString& Rsh);        template<typename Etype> bool operator!=(const JString& Lsh, const Etype& Rsh);       template<typename Etype> bool operator!=(const Etype& Lsh, const JString& Rsh);        template<typename Etype> bool operator<(const JString& Lsh, const Etype& Rsh);        template<typename Etype> bool operator<(const Etype& Lsh, const JString& Rsh);        template<typename Etype> bool operator>(const JString& Lsh, const Etype& Rsh);        template<typename Etype> bool operator>(const Etype& Lsh, const JString& Rsh);        template<typename Etype> bool operator<=(const JString& Lsh, const Etype& Rsh);        template<typename Etype> bool operator<=(const Etype& Lsh, const JString& Rsh);        template<typename Etype> bool operator>=(const JString& Lsh, const Etype& Rsh);        template<typename Etype> bool operator>=(const Etype& Lsh, const JString& Rsh);        template<typename Etype> bool operator>=(const Etype& Lsh, const JString& Rsh);
*/

//--------------------------`

詳細はこちら: [https://www.diffchecker.com/CQp4QycZ](https://www.google.com/url?q=https://www.diffchecker.com/CQp4QycZ&sa=D&source=editors&ust=1702293110641534&usg=AOvVaw0ec2KkoCXDE9qbjxneKtg2)

***

### Plugin Setup and quick start with buleprint code

ThirdPartyのincludeとlibをすべてインストールしたら、engine marketplaceのpluginsディレクトリか、プロジェクトのPluginsディレクトリにプラグインをコピーします。プロジェクトを開けば、プラグインはすぐに見つかります（Edit -> Plugins -> Project -> Networking）：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/39078bc9-1759-4bcb-9e7e-17069ed8243b)

プロジェクト設定に新しいオプションが追加されました： Main Window -> Edit -> Project Settings -> Photon Cloud API -> General：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/07921c66-6b34-4c38-a62a-5df49ebb1e66)

これらのオプションはすべて、<YOUR PROJECT PATH>ConfigacheDefaultGame.ini に保存されます、

Photonクラウドのウェブページで新しいアプリケーションを作成するには、[public-cloud](https://www.google.com/url?q=https://dashboard.photonengine.com/en-US/publiccloud&sa=D&source=editors&ust=1702293110642311&usg=AOvVaw0ia1d5eg3mfEAq7QMBRYaX)にアクセスします。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/01cef582-f56f-484c-bcfa-30670c659af7)

新しいリアルタイム・アプリケーションを作成する

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/eb0588b2-bfc6-4022-84ff-bc5f88817caa)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/52a81e95-6f32-4dcc-865c-d5fc908aa0e9)

> DefaultGame.ini contents:
> ______________________________________________
> [/Script/PhotonCloudAPI.PhotonCloudConfig]
> appVersion=1.0.0
> AppID=[<YOUR APP ID>](https://www.google.com/url?q=https://dashboard.photonengine.com/en-US/publiccloud&sa=D&source=editors&ust=1702293110642923&usg=AOvVaw0BK0wjLz8S9A71U6EMp1ii)
> serverAddress=ns.exitgames.com
> bAutoLobbyStats=True
> ______________________________________________

PhotonCloudApiプラグインにアクセスし、Blueprint code -> Get Configでブループリントでも変更できます。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/11c2a099-f260-4450-bb40-39f2ac7d9755)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/f3367bf1-5d90-4cad-a400-82eeb8aa948b)

-オプションはPhoton Cloud API Configにあります。

### Custom Auth (optional)

クラウドアプリにカスタムログイン（認証）したい場合は、[Photon Cloud Dashboard](https://www.google.com/url?q=https://dashboard.photonengine.com/&sa=D&source=editors&ust=1702293110643460&usg=AOvVaw0mc2C_0eRw4RCIfiE7mlDA)でアプリ用のカスタムサーバプロバイダを作成する必要があります。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/cb65f6ff-f25a-4293-a0fc-8ee20b95db52)

ここでは、JSONレスポンス（プリントアウト）を返すシンプルなPHPアプリでhttps://auth.xixgames.com{"ResultCode":1, "UserId"： "<yourid>"}を返します。ユーザー名とパスワード（パスはMD5でエンコードされている）を取得し、データベースをチェックする独自のログインアプリをPHPで記述する必要があります。

[More info about Custom Auth in Photon website](https://www.google.com/url?q=https://doc.photonengine.com/en-us/realtime/current/connection-and-authentication/authentication/custom-authentication&sa=D&source=editors&ust=1702293110644175&usg=AOvVaw0IgbMgUSg2qosVmExU3MMd)

ブループリントで、PhotonCloudAPI->Connectを実行する前に、値を設定します：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/d819de9f-078c-404b-8dd6-828ae1abe0b2)

**Playfab auth login**
このガイドをご覧ください：
[https://doc.photonengine.com/en-us/realtime/current/reference/playfab](https://www.google.com/url?q=https://doc.photonengine.com/en-us/realtime/current/reference/playfab&sa=D&source=editors&ust=1702293110644594&usg=AOvVaw25vttpE9k3351GrHivkTmB)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/0c1ec74e-5249-4ac5-a8d8-17612f706069)

まず、アプリのPhoton DashboardサイトにタイトルIDのURLを設定し、プラグインの設定にもそのURLを設定する必要があります：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/42240055-0aa4-4a5e-b44b-6642ee731bd4)

コンフィギュレーションにplayfabのシークレットキーを設定しないでください。設計図を使ってログインした後、playfabで秘密のdev apiキーを設定します。

もしユーザーを持っていないなら登録してください：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/117b65d5-8fde-4dbf-bcb6-897eafe18dad)

これは典型的なレジスタのログである：

> ----

> LogPlayFab: Response : {"code":200,"status":"OK","data":{"PlayFabId":"9767E5513AD3F301","SessionTicket":"9767E5513AD3F301--435F8169EAB17A4A-DEF99-8D8F3B3F83CEA77-wO2vhhGAVMw3fIJcqn1PdOjtgp8jnOr8PP7sXIuhmCY=","Username":"jeremiyahmarion","SettingsForUser":{"NeedsAttribution":false,"GatherDeviceInfo":true,"GatherFocusInfo":true},"EntityToken":{"EntityToken":"M

> 3x7ImkiOiIyMDIxLTAzLTMwVDE5OjQyOjM2LjIzNjI0ODdaIiwiaWRwIjoiUGxheUZhYiIsImUiOiIyMDIxLTAzLTMxVDE5OjQyOjM2LjIzNjI0ODdaIiwiaCI6IkYwM0ZGN0VFNDRGQkMyM0MiLCJzIjoiR0NTL1cydUxzR09ocE50U0Y1VXFDVmtJL2lkR3EzaUJSODRtZVBmZ3laaz0iLCJlYyI6InRpdGxlX3BsYXllcl9hY2NvdW50ITVCMDhFNjhGNzBDNzhEMjQvREVGOTkvOTc2N0U1NTEzQUQzRjMwMS82ODY1RTMzQkYyRTA2QUJDLyIsImVpIjoiNjg2NUUzM0JGMkUwNkFCQ

> yIsImV0IjoidGl0bGVfcGxheWVyX2FjY291bnQifQ==","TokenExpiration":"2021-03-31T19:42:36.236Z","Entity":{"Id":"6865E33BF2E06ABC","Type":"title_player_account","TypeString":"title_player_account"}}}}

> LogBlueprintUserMessages: [BP_PhotonCloudObject_C_0] ID:9767E5513AD3F301, user:jeremiyahmarion


> ----

最後に、これがログインを行い、認証トークンを渡す正しい方法です：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/dcb7b91e-abd0-4684-98b6-1c4e93392857)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/1a0605e7-5349-4dd7-b69d-be304583caf6)

結果

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/7bf4a0bf-4bf5-4f20-b16c-9a3789cc5235)

**Photon Cloud API Subsystem**

プラグインとゲームの橋渡しをするのは、PhotonCloudAPIObject というオブジェクトです。これを継承した独自のブループリントまたは C++ クラスを作成し、使用するクラスとして Project Preferences -> Photon Cloud -> Blueprints 設定に参照を追加します。

-DEMO-

この目的のために作成されたすべてのイベントを含む、デモで使用されたブループリントをコピーできます（旧 BP はアクタ、新バージョンは UObject）。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/8f579326-4efa-48f1-b417-e1c1315c6d7d)

**Photon Cloud API Object Blueprintを使用したイベント定義**

Photon Cloud SDKとPhotonCloudAPI Subsystemの橋渡しは、各種イベントのデリゲートによって行われます。以下は、ブループリントとリンクするために利用可能なバインディングの一部です。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/6d9801b5-5931-49e6-972d-487667552da6)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/b1f9b2ba-df4c-4374-8cb9-e877c5d97faf)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/5685503a-afcf-4bbc-9dac-d286cf069df9)

最初に必要なのは接続イベントのデリゲートで、デモのように作成したPhotonCloudAPI BPで定義することができます：

Connect

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/e5ae9395-76c1-4cfd-95f2-3119194d2a85)

あるいは、ブループリントなしで直接PhotonCloudAPIで、どこからでも直接プラグインから参照を取得するように。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/f9978cd7-85e3-4aac-a2a8-bc38f1fd1044)

このイベントを定義したら、あとはConnect関数を呼び出すだけだ。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/d4a91af7-0594-4e2d-866a-d4a8655fa995)

この例では、PhotonCloudAPIサブシステムをシーンから参照し、ウィジェット・プラグインのボタン・イベントで接続しています。この場合も、Join または Create Room を使用します。

ブループリントでバインドする次のイベントは、ルームが参加された、または参加に失敗したことを知るためのイベントです。その前に、さまざまな方法でルームに参加または作成できます：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/b6f033e2-9587-4059-a4da-e14cb65f167f)

Join Roomはルーム名だけでいいのですが、join randomとjoin_or_createはJSONとsqlフィルターを使ってルームを作成したりマッチさせるための初期プロパティのリストを設定することができます。

ランダムルームはロビー名を使用します。もちろん、ゲームルームの代わりにロビーに参加することもできます。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/c7bb272f-9726-473e-baf2-9cb24c4a5bb3)

一度でも参加すれば、ロビーの統計のためにデザインされたこの種のイベントを利用することができる：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/34eb3cf1-57b5-4e01-936b-013e6ccc3ea6)

最後に、ゲームルームに参加した後、イベントに関連した情報を得ることができます。

新しい対局室を作りたい場合、対局室作成ノードを使うこともできます。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/b569fe98-bd98-4beb-97ac-0f128405e81b)

すべての参加または作成ルームは、このデリゲートにリンクされています。

ここから、自分のプレイヤー・ブループリントや他のプレイヤー・ブループリントをスポーンして、位置や回転、スピードなどのデータを送信し始めることができます。

位置、回転、スケールなどの基本的なデータについては、プレイヤー参照を使用した高速なメソッドがあります、

**Sending Player Location and Rotation:**
![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/d1495476-9383-49e6-9493-e8f0f11aac52)

また、空の配列を設定すれば、送信者以外のすべてのプレイヤーに送信されます。オプションは、others、master、または送信者を含むすべてのプレーヤーです。

**受信プレーヤーの位置とローテーション**

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/ead0f5ab-49a8-48a6-a689-e1c557eb1d68)

他のデータ例については、PhysicsBallPawn_BPを開き、例の中の

**Simple player data send**

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/f8c743b2-24e5-4fb1-b78b-0dd5a6cc075e)

の後に入室したプレイヤーデータをキャッシュすることができます。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/fe82598a-d5c1-4d9b-b2d7-a5e896d06f5c)

Photonブルー プリント→プレイヤーポーンに向けて受信：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/5e062f29-2878-4100-a1de-5e5d13fe8e68)


### How to sync Actors: Photon Mechanics

異なるクライアントで同じオブジェクトを同期するには、アクタの名前に基づいて一意のハッシュ名を使用します。まず、アクターが単一の名前を持つ必要があります。マスターは、例えばルーム プロパティを使用して、必要に応じて新しい名前を割り当てることができます。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/9215db71-cf04-4702-9443-1a3ee1a97b39)

photon actorのメカニクスでは、PhotonCloudAPIリファレンスを使用して、このハッシュ名を割り当てる必要があります。また、ブループリント（またはc++クラス）のクラス設定で、Photon Mechanics interfaceを継承します：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/2477af24-0800-4d5e-b751-a9c780788e9a)

しかし、プレーヤーのトランスフォームを同期させたい場合は、プレーヤー専用のメソッドを使用する方がよいことを忘れないでください（より高速で、より少ない帯域幅を消費します）。

これらのデータメソッドを使用すると、データが変更されたときにリモートで関数を呼び出すことができます。

**Actor location/rotation send**

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/68381993-4ad8-41b2-84d7-19b8d99749c1)

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/12f67669-eb8f-490b-8027-e4548b6217af)

PhotonMechanicsCube_Example_53_Blueprintの例を見てください。

**Room properties**

ルームのプロパティを同期させるには、様々なオプションがあります。
![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/9a2fc609-a34c-4731-810f-78ca5b3dcf36)

sending

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/168ab33f-fd02-409d-8489-2f5cca780583)

ネットワークからのプロパティの取得

**Players properties**

プロパティはJSONで、自分のプレーヤーから送信したり、他のプレーヤーから受信したりできます。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/52917a26-1c4a-4cbd-9c35-7e234fe5815a)

このBPの例では、NewPropertyのみをintとしてvalue=6に設定します。次のようにリスナーバインディングから受け取ることができます。

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/9b8f03bf-a568-4124-bc8a-544912dc54d0)

あるいは、プレイヤーナンバーを渡し、フォトンにプレイヤーのプロパティを問い合わせることもできる：

![image](https://github.com/skyhelper321/PhotonUE/assets/80879542/cc636db3-84f3-499a-b305-1fc9498c4626)

### Photon voice module

音声を送るには音声入力（マイク🎙）が必要です。また、他のクライアントの声を聞くためにも音声デバイスが必要です。

プラグインのボイス設定でボイスアプリのIDを設定した後、ボイスプッシャーを作成します。その後、通常のフォトンクラウドクライアントのようにルームに接続し、参加することができます。

ボイスモジュールを無効にしますか？

PhotonCloudAPI.upluginをテキストエディタで編集し、voiceモジュールを削除してください。