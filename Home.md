# S88-NG

![GitHub commits since latest release (by SemVer including pre-releases)](https://img.shields.io/github/commits-since/Gressling/S88/3-alpha)
![GitHub contributors](https://img.shields.io/github/contributors/Gressling/S88)
![GitHub issues](https://img.shields.io/github/issues/Gressling/S88)
[![DOI](https://zenodo.org/badge/664350527.svg)](https://zenodo.org/badge/latestdoi/664350527)

This **namespace dictionary** (https://s88.codes) is inspired by the original Siemens S88 definition. The vocabulary consolidates many flavors of today's XML-based batch standards (see examples in the transformation folder). It is designed to focus on labs, experiments, and semi-batch environments. As a reference for the original, we call it **S88-Next Generation (NG)**.

It contains unit operations, batch information, and experiments and is a structured framework like the original S88 used in industrial automation and process control. We also follow a hierarchical XML structure. Within this taxonomy, unit operations are identified, representing specific manufacturing processes. 

### Master (Recipe) and Control (Time series) perspectives

The namespace includes both information, first encompassing all the relevant data and parameters required to execute a batch successfully and second the collection of _post-experiment data_ like time series. 

## Design principles

It is:

* Easy to read, de-normalized, i.e. _linear_ 
* Lab worker perspective
* Data science perspective
* many Jupyter notebooks as examples
* Definitions are vendor agnostic
* Small to medium scale
* Covers Chemistry, Formulation, manual work steps, and Bioprocessing

It is not:

* No reactor management system or console
* Avoids collections (like `<reaction>`, `<queue>` or `<hardware>` in other namespaces)
* No compiler or GUI needed 
* not IT program or system perspective
* (Not for DoE's, and PAR's, that is a different namespace)
*  _Not designed to cover the full complexity of batch processing. It addresses the understanding of the processes and is designed with data science in mind._

## Taxonomy

Information instantiated with this namespace includes details about the recipe, setpoints, and various process parameters necessary for the batch process. Furthermore, it accommodates experiments, which are specialized batches for testing, optimizing, or researching process parameters and overall performance.

## Benefits

One of the primary benefits is its emphasis on modularization and reusability. Organizing processes and operations in a structured manner makes it easier to configure, modify, and manage batch processes efficiently.

* Adherence to this standardized framework streamlines batch process management, reducing engineering time and improving process flexibility. 
* It also facilitates seamless integration with different equipment and control systems, enabling smoother operations in complex manufacturing environments. 
* Additionally, the namespace ensures a clear separation between procedural control (defined in recipes) and equipment control, simplifying system upgrades and modifications. 

Overall, a namespace plays a crucial role in data science to foster data-driven decisions.

## Workflow
From the plan of a process to the real process recording:

![image](https://github.com/Gressling/S88-NG/assets/21124662/73267ef1-cf7d-4694-a0ad-21088398fae8)

## Why XML?

XML namespaces are a way of avoiding element name conflicts. JSON __can__ be validated but is not designed for that. Also style tranformations (XSLT) and query like XPath is for XML designed.

