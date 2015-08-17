# New sdXchange project structure

## Background

New design was introduced to address existing project structure 
issues and to make sdXchange solution easy scalable and easy 
distributable both as a ready to use application and sources 
for further participation.

## Overview

To address requirements, mentioned in the Background section, all
project parts were split on set of modules and modules were grouped 
into three big bundles.

1. **Translation modules.** This bundle includes modules which are purely
focused on modules transformation to a from particular format/formats, 
specific for each module.

2. **sdXchange SDK.** This is a set of modules which are representing core
of the project which is required for modules development in both means:
    - development of plug-ins for the sdXchange solution ( *sdx_plugin_api* )
    - development of translators ( *sdx_core* )
Also, SDK includes module for reading and writing XMILE based models. 
Since XMILE is a standard for system dynamics models, it was decided to
include *sdxmod_xmile* into the SDK instead of "Translation modules" bundle

3. **Internal tools.** This is a set of modules required for some internal 
test of build operation. For example, sdx_doc is required to generate modules
documentation which is automatically published on the sdXchange GitHub pages site

[[images/Modules_structure.png]]

## Continuous integration

Our project has a continuous integration based on Jenkins CI which is deployed 
at http://dev.i-perl.ru/jenkins and at this moment consists of two jobs:

1. **sdXchange_build** - this job performs compilation and building of all modules 
and applications available in the repo.

2. **sdXchange_publishModulesDoc** - this job collects all the available modules documentation,
put it together in a single markdown page and publish it to the sdXchange on the GitHub pages site 
here [http://sdxchange.github.io/SDXlate/modules.html]

Following schema shows a development process flow

[[images/Project_CI_flow.png]]