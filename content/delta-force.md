# delta-force
- Delta Force 參考網路資訊+個人學習筆記


## 更新資訊
- [更新內容](./release-notes.md)

## 遊戲模式
- [烽火地帶](./modes/烽火地帶.md)
- [黑潮爆破](./modes/黑潮爆破.md)

> 目前地圖、觀念、改槍碼與武器排行內容皆以烽火地帶為主；黑潮爆破內容將於其模式頁獨立整理。

## 遊戲設定
### 1. 鍵/鼠操作優化
- **鍵位設定**: 
    - (暫無內容)
- **個人滑鼠設定**: 
    - 外部靈敏度：`1300 DPI`
    - 遊戲內靈敏度：`3`

### 2. 彈道調校專題 (`sy想睡觉了`)
> 💡 **核心邏輯**：透過調整係數，將彈道分佈從散亂的「圓圈/人字」收束為精準的「米/1字」。

#### 🎯 彈道分佈診斷
- ❌ **不合格**：彈道呈 `圓圈` 或 `人` 字型。
    - *原因：容易脫離控制。*
- ✅ **合格**：彈道呈 `米` 或 `1` 字型。
    - *原因：適合手腕聯動手臂操作。*

#### ⚙️ `建議`參數設置
- **滑鼠靈敏度**：`3`
- **垂直係數**：`1.0` ~ `1.2`
- **水平係數**：`0.7`

#### 🔬 彈道收束演算法
$$\text{垂直係數} \le \text{水平係數} \times 1.4$$

> ⚠️ **調校心得**：
> 當 $\text{垂直} > \text{水平} \times 1.4$ 時，彈道會因為垂直補償過度，導致極難控制橫向位移。

#### 🔗 參考來源
- [完美的灵敏度怎么调？全网最专业的導師來教你！](https://www.bilibili.com/video/BV1xMS9BnEE8/?t=74.6) — `sy想睡觉了`
- [三角洲控枪神术细节之无后座](https://www.bilibili.com/video/BV1S6wXzXEKz/?spm_id_from=333.1387.homepage.video_card.click&vd_source=3e6241ea6065bcf4f9a52bba4006255b) — `sy想睡觉了`
---
### 3. 特殊流派設定
- **光速流**: 分兩個派系，光速開鏡流以及光速開鏡移速流。

    **光速開鏡流**: S8賽季因為可實施`開鏡 & 開火`同鍵位，當`操控拉到160ms`導致開火會快速拉槍，近乎於腰射，此又稱 `光速開鏡流`
        ![11萬光速流粑粑槍](./assets/11萬光速流粑粑槍.png)
    
    **光速開鏡移速流**: 以`開鏡移速`為主軸的光速流，思路為開鏡移速拉滿，後改舉搶穩定性(+8點，效益最高)，剩下補後座力控制，適合 `後座力較低`的武器，護甲建議選配`精英防彈背心`。

#### 🔗 參考來源
- [11万光速流勇士 鼠鼠必学的粑粑神枪 得吃400万！【三角洲行动】](https://www.bilibili.com/video/BV1LDQcBfEXM/?vd_source=3e6241ea6065bcf4f9a52bba4006255b) — `库特菌`
- [库特菌公开「开镜移速流改枪」的核心思路，及其头甲推荐](https://www.bilibili.com/video/BV1My5Q6NE2z/?vd_source=3e6241ea6065bcf4f9a52bba4006255b) — `库特菌`

### 4. 聲音設定
- **S9最新聲音設定**: [三角洲S9最新声音设置，小白跟着调也能学会听声辩位 - By 小全三角洲行动](https://www.bilibili.com/video/BV14KokBBEDz/?vd_source=3e6241ea6065bcf4f9a52bba4006255b)
    
    ![三角洲S9最新声音设置](./assets/三角洲S9最新声音设置_小白跟着调也能学会听声辩位.png)


## 💡 角色人物
### 🔗 角色操作與細節 (影片連結)

* **攻擊位**
    - (暫無內容)
* **支援位**
    - (暫無內容)

* **工程位**
    - **牧羊人(老黑)**
        - **推薦主播:**
            [库特菌](https://space.bilibili.com/69307?spm_id_from=333.337.search-card.all.click)

    - **比特**
        <details>
        <summary>无人Noone</summary>

        - [全网最详细比特焚决！一期视频让你从0成为团队中的全能高手](https://www.bilibili.com/video/BV1jLD9BzEug/?vd_source=3e6241ea6065bcf4f9a52bba4006255b)
            - **重點紀錄**：03:24 應用玻璃無線延伸的特性來遠距離使用煙霧/小蜘蛛。
        </details>

        <details>
        <summary>終南雨</summary>

        - [全网最细比特焚绝，想玩好比特？看完这个视频，学到就是赚到！](https://www.bilibili.com/video/BV1GXG16mEwh/?spm_id_from=333.337.search-card.all.click&vd_source=3e6241ea6065bcf4f9a52bba4006255b)
            - **重點紀錄**：00:43 `小`蜘蛛最遠行進距離`40`米且`移速略低於角色奔跑`。
            - **重點紀錄**：01:06 `滴滴聲表示蜘蛛成功索敵`。
            - **重點紀錄**：00:51 `大`蜘蛛最遠行進距離`130`米且`移速等於角色奔跑`。
            - **重點紀錄**：01:10 `小`蜘蛛咬到人後`大`蜘蛛`無視路徑自動索敵`。
            - **重點紀錄**：02:59 可以透過玻璃無線延伸煙霧`但是S9賽季改動為視角越高丟的越遠`。
            - **重點紀錄**：03:11 另外無限延伸大於`70`米`必須用右鍵瞬發`。
            - **重點紀錄**：03:19 `煙霧有減速效果`。
            - **重點紀錄**：03:23 `蜘蛛&煙霧最選佈置距離為70米，超過距離會直接銷毀且不返回CD`。

        - [全网最细比特焚绝！实战想玩好比特？看完这个视频，让你实战玩比特厉害！](https://www.bilibili.com/video/BV1A7Vp6TE6n/?spm_id_from=333.1387.homepage.video_card.click&vd_source=3e6241ea6065bcf4f9a52bba4006255b)
            - **重點紀錄**：先放`大`蜘蛛吸引敵方直架槍線。
                - 放小蜘蛛咬人，成功咬人後放`第一個煙隔斷/防槍線`。
                - `放最後一個煙到敵方附近形成煙透`
                - 打煙透的時候盡量`趴下`，防止混煙槍線
        </details>

    - **深藍**
        - **推薦主播:**
            [Haruka_遙](https://space.bilibili.com/15362534?spm_id_from=333.337.search-card.all.click)

        
        - **小技巧教學**
            *肘擊要`肘兩下`，因為一下起身時間是0.7秒，第二下時間為1.4秒，這樣比較穩定繞道敵人後面切換武器進行擊殺
            *131切槍: 因為起盾到切換武器動畫時間較長，可以透過131(主武器1-->近戰武器-->主武器1)達成快速切槍
            <details>
            <summary>三角洲丢包尊者</summary>

            - [【全网首发】深蓝改键100%实现31切枪技巧，看完人人都会](https://www.bilibili.com/video/BV1nxcDz8ERd?vd_source=3e6241ea6065bcf4f9a52bba4006255bspm_id_from=333.788.player.player_end_recommend&trackid=web_related_0.router-related-2479604-d9wfs.1776223841167.507)
            </details>

            <details>
            <summary>Ghost_Wolf_L</summary>

            - [哈基盾：盾这下真牛大了](https://www.bilibili.com/video/BV1WbwKzyErh/?spm_id_from=333.337.search-card.all.click&vd_source=3e6241ea6065bcf4f9a52bba4006255b)
                - **時間戳記**：00:00 31切槍，預設切換到1號武器:1,切換到2號武器:2；把設定都改到 1，就可以實施31切槍，需求是`兩把武器` & `主武器要放在2號武器欄位`
                - **時間戳記**：00:33 一鍵防抬手，需求是`大招` & `戰術道具 1 or 2`一同綁定即可，推薦`大招` & `鉤爪`互綁。
                - **時間戳記**：00:48 一鍵開合盾(`基於一鍵防抬手設定`)，需求是`大招` & `戰術道具 1 or 2` & `空出來的武器欄位` 一同綁定即可。
                - **`額外注意事項`**：`大戰場無法使用一鍵31切槍`。
            </details>

            <details>
            <summary>隔心GX</summary>

            - [仅需按一个键的深蓝31切枪和扇贝盾教学！手残党最狂喜的一集！](https://www.bilibili.com/video/BV1wbD1BZEsQ/?vd_source=3e6241ea6065bcf4f9a52bba4006255b)
                - **時間戳記**：01:01 31切槍。
                - **細節說明**: 預設切換到1號武器:1,切換到2號武器:2；把設定都改到 1，就可以實施31切槍，需求是`兩把武器` & `主武器要放在2號武器欄位`
                - **時間戳記**：03:09 一鍵扇貝盾。
            </details>

            <details>
            <summary>空白永不败北or</summary>

            - [深蓝嘲讽流切枪](https://www.bilibili.com/video/BV17oXRB7EPW/?vd_source=3e6241ea6065bcf4f9a52bba4006255b)
                - **時間戳記**：00:30 檢視武器 & 1號武器一同綁定設置。
                - **細節說明**: 將檢視武器 & 1號武器一同綁定設置以達成快速切槍的設定`且可以單槍操作；速度比31改鍵慢，但快於手搓31切槍`
                ![切槍說明](./assets/深蓝嘲讽流切枪.png)
            </details>
        

* **偵查位**

---
## 三角洲行动固排干员搭配公式 (`骑士小饼`)

* **健康隊伍搭配**
    - 一號位/兼職指揮: 威龍/駭爪
    - 偵查位: 駭爪/露娜
    - 煙位: 紅狼/蜂醫/蠱/烏魯魯
    - 投擲位: 紅狼/牧羊人/烏魯魯/露娜

---

## 烽火地帶地圖與觀念
- **地圖進攻思路:**
    * [零號大壩](maps/零號大壩.md)
    * [長弓溪谷](maps/長弓溪谷.md)
    * [航天基地](maps/航天基地.md)
    * [巴克什](maps/巴克什.md)
    * [AZ3核電站](maps/AZ3核電站.md)
    * [觀念分析](tactics/觀念分析.md)
    * [實況主心得分享](tactics/實況主心得分享.md)
            
- **地圖攀爬點位教學:**
    * **推薦主播:**
    [勤捞小蜜蜂](https://space.bilibili.com/3494372861545409?spm_id_from=333.788.upinfo.detail.click)

---
## 烽火地帶槍械資訊
- [改槍碼庫](./weapon_codes.md)

    <details>
    <summary>📦 點擊展開/折疊 參考主播改槍碼資訊來源</summary>

    * Always聪聪
        * [B站](https://space.bilibili.com/52717408/dynamic?spm_id_from=333.1007.0.0)
        * [YT](https://www.youtube.com/@AlwaysCongCong)

    * 库特菌
        * [B站](https://space.bilibili.com/69307?spm_id_from=333.337.0.0)
        * [YT](https://www.youtube.com/@%E5%BA%93%E7%89%B9%E8%8F%8C%C2%B7%E4%B8%89%E8%A7%92%E6%B4%B2)

    * 睡大 Still_Sleepy
        * [YT](https://www.youtube.com/@TWStillSleepy)

    </details>

- [槍械賽季排行](./weapon-stats.md)
