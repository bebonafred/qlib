.. _installation_zh:

============
安装
============

.. currentmodule:: qlib


``Qlib`` 安装
=====================
.. note::

   `Qlib` 支持 `Windows`、`Linux` 和 `macOS`。推荐在 `Linux` 下使用 `Qlib`。``Qlib`` 支持 Python 3.8 至 3.12。

用户可以通过以下命令使用 pip 轻松安装 ``Qlib``：

.. code-block:: bash

   pip install pyqlib


此外，用户也可以通过源代码安装 ``Qlib``，步骤如下：

- 进入 ``Qlib`` 的根目录（即存在 ``setup.py`` 文件的目录）。
- 然后，执行以下命令安装环境依赖并安装 ``Qlib``：

   .. code-block:: bash

      $ pip install numpy
      $ pip install --upgrade cython
      $ git clone https://github.com/microsoft/qlib.git && cd qlib
      $ pip install .

.. note::
   推荐使用 anaconda/miniconda 配置环境。``Qlib`` 需要 lightgbm 和 pytorch 包，请使用 pip 安装。



使用以下代码验证安装是否成功：

.. code-block:: python

   >>> import qlib
   >>> qlib.__version__
   <最新版本号>
