
# 概要
- 開発メモ

### error and solution
`
is not a block device.
`

`
sudo mount --bind {マウント元} {マウント先}
`

### docker
- {リポジトリ?}:{イメージ名}
    - 例: nvidia/cuda:12.3.2-cudnn9-runtime-ubuntu22.04

### コンテナ
- C+ チュートリアル用
image: cpp_tutorial
container: cpp_tutorial_cnt



### WSL/Ubuntu にgpu入れる(Windows)
前提として nvidia-smi コマンドは使える
- dxdiag
    - GPU 調べる
- uname -m
    - 構成確認
- 下記のサイトで対応するバージョンを調べる
    - https://www.nvidia.com/Download/index.aspx?lang=en
    `
    Version:	550.67
    Release Date:	2024.3.19
    Operating System:	Linux 64-bit
    Language:	English (US)
    File Size:	292.53 MB
    `
- 下記のコマンドでエラー。原因と対処法が不明。
    - sudo apt install nvidia-driver-550
