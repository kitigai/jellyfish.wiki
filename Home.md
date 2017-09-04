# Tensorflow GPU 環境作成

Ubuntu(デスクトップ版)の場合  
詳しくは [公式](https://www.tensorflow.org/install/install_linux#CommonInstallationProblems)を見る！

1. CUDA入れる編  
GPGPU用のツールを入れる
    1. グラボが刺さってることを確認
    2.  cuda(後で入れるよ)が動くgpuか確認  
        `lspci | grep -i nvidia`
    3. NVIDIAのドライバ(nvidia-375)使ってることを確認  
        `システム設定 -> ソフトウェアとアップデート -> 追加のドライバー`
    4. システムカーネルとかちゃんとしてるよねって確認  
        `$ sudo apt-get install linux-headers-$(uname -r)`
    5. [ここ](https://developer.nvidia.com/cuda-downloads)でCUDAを落とす
        `Linux -> x86_64 -> Ubuntu -> 16.04
    6. 落としてきたのをインストール  
        `$ cd ~/.Download`  
        `$ sudo dpkg -i <ダウンロードした名前>.deb`
        `sudo apt-get update`
        `sudo apt-get install cuda`
    7. パス通す  
        `$ vi ~/.bashrc`  
        以下を.bashrcの一番下にコピペ  
        `export PATH=/usr/local/cuda-8.0/bin${PATH:+:${PATH}}`  
        `export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64\
                         ${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}`
    8. 完!

2. cuDNN入れる編  
開発すんのに必要
    1. [ここ](https://developer.nvidia.com/rdp/cudnn-download)行く  
        ※NVIDIA DEVELOPERのアカウント要求されたら作成する。
    2. cuDNN v6.0 (cuDNN v6.0 Library for Linux)をダウンロード
    3. インストール  
        `tar -xzvf <ダウンロードファイル名>.tgz`  
        `$ sudo cp cuda/include/cudnn.h /usr/local/cuda/include`  
        `$ sudo cp cuda/lib64/libcudnn* /usr/local/cuda/lib64 `  
        `$ sudo chmod a+r /usr/local/cuda/include/cudnn.h /usr/local/cuda/lib64/libcudnn*`  
    4. 完!!
5. よくわからないけど後で便利らしいから入れる
    `$ sudo apt-get install libcupti-dev`

4. Tensorflow 入れる編
    1. pipで入れるのが楽
        ` pip3 install tensorflow-gpu`
