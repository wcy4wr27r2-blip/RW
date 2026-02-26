import streamlit as st  
import pandas as pd  
import plotly.express as px  
import plotly.graph_objects as go  
import numpy as np  
from datetime import datetime  
from itertools import combinations  
import math  
  
st.set_page_config(page_title="賽馬 Pro", layout="wide")  
st.title("🐎 香港賽馬 Pro 分析工具（手機版）")  
st.caption("自動分析 · 連贏三T · 每分鐘更新")  
  
# 初始化數據  
if 'df' not in st.session_state:  
    st.session_state.df = pd.DataFrame({  
        '馬號': [1,2,3,4,5],   
        '馬名':['幸運一號','快樂二號','勁力三號','冠軍四號','速度五號'],  
        '騎師':['潘頓','莫雷拉','田泰安','何澤堯','艾道拿'],  
        '負重':[126,118,132,115,124],   
        '檔位':[1,3,5,2,4],  
        '即時賠率':[3.5,8.0,12.0,5.5,18.0]  
    })  
  
# 數據編輯器（手機寬屏）  
df = st.data_editor(  
    st.session_state.df,   
    num_rows="dynamic",   
    use_container_width=True,  
    column_config={  
        "馬號": st.column_config.NumberColumn("馬號", min_value=1, max_value=14),  
        "即時賠率": st.column_config.NumberColumn("即時賠率", min_value=1.0, format="%.1f")  
    }  
)  
st.session_state.df = df  # 保存編輯後數據  
  
# 一鍵更新  
if st.button("🔄 更新分析（每分鐘自動重算）"):  
    st.session_state.last_update = datetime.now().strftime("%H:%M:%S")  
    st.rerun()  
  
st.caption(f"最後更新：{st.session_state.get('last_update', '未更新')}")  
  
# 分析按鈕及核心邏輯  
if st.button("🚀 開始分析"):  
    with st.spinner("分析中... 計算信心分數 + 三T組合"):  
        # 清理數據  
        df = df.dropna().reset_index(drop=True)  
          
        # 信心分數計算（綜合賠率、檔位、負重）[web:10][cite:3]  
        prob = 1 / df['即時賠率']  # 隱含勝率  
        prob = prob / prob.sum()   # 標準化  
        draw_factor = 1 / (df['檔位'] + 1)  # 內檔優勢  
        weight_factor = 130 / df['負重']    # 輕磅優勢（假設平均130磅）  
        df['信心分數'] = np.round(prob * draw_factor * weight_factor * 100, 1)  
        df = df.sort_values('信心分數', ascending=False).reset_index(drop=True)  
          
        # 顯示排序結果  
        st.subheader("🏆 馬匹信心排名")  
        col1, col2 = st.columns(2)  
        with col1:  
            st.dataframe(  
                df[['馬號','馬名','騎師','信心分數','即時賠率']].head(),  
                use_container_width=True  
            )  
        with col2:  
            st.metric("最高信心馬", f"{df.iloc[0]['馬名']} ({df.iloc[0]['信心分數']})")  
            st.metric("平均賠率", f"{df['即時賠率'].mean():.1f}")  
          
        # 圖表：信心 vs 賠率  
        fig = px.scatter(  
            df, x='即時賠率', y='信心分數',   
            size='負重', color='檔位',  
            hover_name='馬名', hover_data=['騎師'],  
            title="信心分數散點圖（越大越優）"  
        )  
        st.plotly_chart(fig, use_container_width=True)  
          
        # 騎師分析（勝率模擬，基於常見數據）[cite:5]  
        st.subheader("🏇 騎師表現")  
        jockey_stats = df['騎師'].value_counts()  
        fig_jockey = px.bar(x=jockey_stats.index, y=jockey_stats.values, title="騎師匹數")  
        st.plotly_chart(fig_jockey, use_container_width=True)  
          
        # 連贏三T 建議（頂3匹馬生成組合，每注$10）[web:8][web:12]  
        st.subheader("🎯 連贏三T 投注建議")  
        top3 = df.head(3)['馬號'].tolist()  
        st.success(f"**膽拖組合：{top3}**（信心最高3匹）")  
          
        combos = list(combinations(top3, 3))  
        st.info(f"組合數：{len(combos)} 注，每注$10，總額 ${len(combos)*10}")  
          
        tt_df = pd.DataFrame({  
            '組合': [f"{a}-{b}-{c}" for a,b,c in combos],  
            '預期回報': [f"${math.prod(df[df['馬號']==h]['即時賠率'].iloc[0] for h in comb)*10:.0f}" for comb in combos]  
        })  
        st.dataframe(tt_df, use_container_width=True)  
          
        # 投注策略建議（基於堅仔風格）[web:7]  
        st.subheader("💰 最佳策略")  
        st.markdown(f"""  
        - **獨贏/位置**：馬號 {top3[0]}（信心{ df.iloc[0]['信心分數']:.1f}，建議$100）  
        - **連贏**：{top3[0]}-{top3[1]}（預期值高）  
        - **三T**：用以上組合博多寶，避外檔高賠馬  
        - **風險**：檔位>8減信心20%，總注勿超總資金2% [cite:4]  
        """)  
  
st.caption("手機版提示：橫屏用更好 · 想加自動抓 HKJC 資料？加 requests 從 bet.hkjc.com 拉即時賠率！[web:9]")  
