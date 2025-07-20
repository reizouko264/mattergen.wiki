# Dockerコンテナ作成
`docker run -it --name <CONTAINER_NAME> --gpus all -v /mnt/c/<FOLDER_NAME>:/data pytorch/pytorch:2.6.0-cuda11.8-cudnn9-devel`
# 仮想環境作成
* `pip install uv`
* `uv venv .venv --python 3.10`
* `source .venv/bin/activate`
# Git-lfsのインストール
* `apt-get update`
* `apt-get install -y software-properties-common`
* `add-apt-repository universe`
* `apt-get update`
* `apt-get install -y git-lfs`
* `git lfs install`
# mattergenインストール
* `git clone https://github.com/microsoft/mattergen.git`
* `cd mattergen`
* `uv pip install -e .`
* `git lfs pull -I checkpoints/mattergen_base --exclude="" `←意味ないかも。git cloneで取得済みになってそう。
# mattergenの実行
READMEの通りに実行した。

