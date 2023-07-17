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

아래 링크 참고
(https://cheris8.github.io/etc/MD-Jupyter-to-Markdown/)[https://cheris8.github.io/etc/MD-Jupyter-to-Markdown/]
