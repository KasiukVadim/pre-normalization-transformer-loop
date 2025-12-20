|test| |codecov| |docs|

.. |test| image:: https://github.com/intsystems/ProjectTemplate/workflows/test/badge.svg
    :target: https://github.com/intsystems/ProjectTemplate/tree/master
    :alt: Test status
    
.. |codecov| image:: https://img.shields.io/codecov/c/github/intsystems/ProjectTemplate/master
    :target: https://app.codecov.io/gh/intsystems/ProjectTemplate
    :alt: Test coverage
    
.. |docs| image:: https://github.com/intsystems/ProjectTemplate/workflows/docs/badge.svg
    :target: https://intsystems.github.io/ProjectTemplate/
    :alt: Docs status


.. class:: center

    :Название исследуемой задачи: Physical Interpretation of Attention
    :Тип научной работы: M1P/НИР/CoIS
    :Автор: Дмитрий Андреевич Василенко, Илья Дмитриевич Степанов, Глеб Андреевич Карпеев, Вадим Александрович Касюк
    :Научный руководитель: Грабовой Андрей Валериевич, кандидат физико-математических наук
    :Научный консультант(при наличии): степень, Фамилия Имя Отчество

Abstract
========
This work studies looped transformers — architectures in which the same transformer block is applied iteratively to the state, forming a discrete dynamical system. This approach strengthens the model’s inductive biases and improves its reasoning capabilities. We analyze the stability of the iterative transformer block via its Jacobian, generalizing recent results on the dynamics of recurrent self-attention. In particular, we derive an upper bound on the spectral norm of the Jacobian of the full block (MSA + FFN + RMSNorm) and show that RMS normalization plays a key role in suppressing gradient growth as the update step increases. Moreover, we prove that for large values of the update-step parameter, the spectral norm of the Jacobian remains bounded, which ensures stability of the iterative dynamics — an effect arising from a compensating interaction between activation scaling and the structure of RMSNorm. We also conduct numerical experiments on synthetic data and on CIFAR-10 that confirm the Jacobian-based conclusions, investigate convergence of the iterative process, and compare theoretical bounds with empirical spectral norms. The results provide a deeper understanding of the stability mechanisms of looped transformers and pave the way for designing more robust and well-founded architectures for reasoning tasks.

Research publications
===============================
1. 

Presentations at conferences on the topic of research
================================================
1. 

Software modules developed as part of the study
======================================================
1. A python package *mylib* with all implementation `here <https://github.com/intsystems/ProjectTemplate/tree/master/src>`_.
2. A code with all experiment visualisation `here <https://github.comintsystems/ProjectTemplate/blob/master/code/main.ipynb>`_. Can use `colab <http://colab.research.google.com/github/intsystems/ProjectTemplate/blob/master/code/main.ipynb>`_.
