Morphologist developers doc
===========================

This is a developers doc. :morphologist:`To see the users doc, see here <index.html>`.

Morphologist pipeline, CAPSUL-based version
-------------------------------------------

High-level pipeline:
++++++++++++++++++++

:ref:`morphologist.capsul.morphologist.Morphologist`

All processes and pipelines:
++++++++++++++++++++++++++++

:ref:`capsul`

.. toctree::

    process_docs/morphologist/capsul/index.rst


Morphologist-DeepSulci
++++++++++++++++++++++

:morphodeep_dev:`The Deep-learning-based sulci identification and sulcal patterns detection processes <index.html>`


Example of use in Capsul
++++++++++++++++++++++++

Download code: `morpho_completion.py <_static/examples/morpho_completion.py>`_

.. literalinclude:: _static/examples/morpho_completion.py


Data selection
++++++++++++++

Selecting data for input or outputs of Morphologist may be eased using a specialized :py:class:`~capsul.datasel.data_selector.DataSelector` which can, amongst other, parse organized raw BIDS or Morphologist directories, or take a list of files, or a JSON dict or file.

.. automodule:: morphologist.datasel.morpho_selector
    :members:
