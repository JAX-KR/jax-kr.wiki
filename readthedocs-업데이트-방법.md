최상단의 `docs` 디렉토리를 보면 아래와 같은 구조로 구성되어있다.

```
.
├── build
│   ├── doctrees
│   └── html
│       ├── _sources
│       └── _static
└── source
    ├── JAX101
    │   ├── index.rst
    │   ├── ~~~.md
    │   └── ~~~.md
    ├── _static
    │   ├── jax-kr.png
    │   └── style.css
    ├── _templates
    │   └── layout.html
    ├── conf.py
    ├── index.copy
    ├── index.rst
    └── requirements.txt
```
이 중 업로드는 `docs/source/`에 있는 파일들만 사용한다.

## .ipynb -> .md 변환

링크 참고
https://cheris8.github.io/etc/MD-Jupyter-to-Markdown/


## 업로드 파일 준비

먼저 업로드 할 파일을 `docs/source/index.rst`에 등록해야 한다.

ReadtheDocs 화면 왼쪽의 카테고리 목록을 생성하고 싶다면 따로 폴더를 생성해야 한다.
폴더에는 `index.rst`와 보여줄 페이지 `.md` 파일을 갖고있어야 한다. 여기서는 'JAX101'이라는 폴더를 예시로 사용하겠다.
```
└── source
    └── JAX101
        ├── index.rst
        ├── ~~~.md
        └── ~~~.md
```

위와 같은 구조를 통해 'JAX101'이라는 폴더에 있는 파일들끼리 카테고리화 하여 보여주고자 한다. 폴더에 있는 파일들을 하나의 카테고리로 묶기 위해서는 해당 카테고리의 `index.rst` 파일이 필요하며 작성법은 아래와 같다.

* 파일의 최상단에서 카테고리의 이름을 설정할 수 있다.
* `maxdepth`는 h 몇까지 카테고리로 표현할건지를 나타내는 옵션이다. 어떻게 해야할지 모른다면 그냥 1로 설정하면 된다.
* 하나의 카테고리로 묶어 업로드할 `.md` 파일들을 나열해준다.

```
Tutorial: JAX 101
==============================================

.. toctree::
   :maxdepth: 1
   :caption: Tutorial

   01-jax-basics-translated.md
   형섭초벌_Jitting_functions_in_JAX.md
   Automatic_Vectorization_in_JAX.md
   Advanced_Grads_1차검수반영완료.md
   Pseudo_Random_Numbers_in_JAX.md
   Working with Pytrees.md
   JAX_Parallelism_현아.md
   Stateful_Computations_in_JAX.md
```

## 카테고리 등록

준비가 완료되면 `docs/source/index.rst`에 `docs/source/JAX101/index.rst` 파일을 등록해준다.

```
.. toctree::
   :hidden:
   :maxdepth: 1

   JAX101/index
```

## push

이제 github에 push해주면 자동으로 readthedocs에 올라간다.(업데이트 소요 시간 몇 분 걸림)



## 지켜야하는 규칙

### 제목

.md 파일의 최상단은 제목을 넣어줘야한다. 
h1으로 넣어주면 readthedocs 사이트에서 왼쪽 목차+페이지 제목으로 사용된다.

### colab 아이콘
형식은 아래와 같이 html 형식으로 작성해줘야한다.
```md
<a href="https://colab.research.google.com/github/google/jax/blob/main/docs/jax-101/06-parallelism.ipynb" target="_parent"><img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"/></a>
```

아래와 같이 마크다운 링크 삽입 방식으로 넣으시면 readthedocs 빌드시 오류가 발생한다.
```md
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/google/flax/blob/main/docs/notebooks/full_eval.ipynb)  
```

### 줄긋기 관련 오류
md에서 자주 사용하는 "---"으로 구분하는 선을 만들게 되면 현재 readthedocs에 반영할 때 에러가 발생하고 있습니다. 그렇기에 구분하는 선을 사용하면 안됩니다!