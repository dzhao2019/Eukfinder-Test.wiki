Table of Contents
=================
1. [Introduction](#introduction)
2. [System Requirements](#system-requirements)
3. [Installation](#installation) 
4. [Eukfinder Database Structure](#eukfinder-databases)
5. [Standard Eukfinder Database](#standard-eukfinder-database)
6. [Classification Command Line](#classification)
7. [Output Formats](#output-formats)
8. [Custom Databases](#custom-databases)
9. [Masking Low-Complexity Sequences](#masking-of-low-complexity-sequences)
10. [Eukfinder Variables](#eukfinder-variables)

Introduction
============

Eukfinder is designed for the classification of eukaryotic sequences in metagenomic data. It processes Illumina short reads (Eukfinder_short) and assemblies/long-read data (Eukfinder_long) through automated classification steps. Users can also apply an additional manual binning workflow to refine nuclear and mitochondrial genomes.

Features:
- reference-independent and cultivation-free
- separate reads or contigs into five groups: Bacteria, Archaeal, Eukaryotic, Viral, and Unknown.
- generate a fasta file with Euk and unknown contigs for binning



System Requirements
===================

* **Disk space**: 

* **Memory**: 

* **Dependencies**: 

    **MacOS NOTE:** MacOS and other non-Linux operating systems are *not*
    explicitly supported by the developers.

* **Network connectivity**: 




Installation
============

To begin using Eukfinder, you will first need to install it, and then
either download or create a database.


Eukfinder Databases
==================



Standard Eukfinder Database
==========================



Classification
==============
Read-Preparation-Step

Run-Eukfinder-for-Illumina-short-reads

Run-Eukfinder-for-Long-reads-or-MAGs

Output Formats
==============



Sample Report Output Format
---------------------------



Custom Databases
================

We realize the standard database may not suit everyone's needs.  Eukfinder
also allows creation of customized databases.



Masking of Low-complexity Sequences
===================================

Low-complexity sequences, e.g. "ACACACACACACACACACACACACAC", are known
to occur in many different organisms and are typically less informative
for use in alignments; the BLAST programs often mask these sequences by
default.  




Eukfinder Variables
==============================

