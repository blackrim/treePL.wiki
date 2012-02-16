The basic things that you need to run treePL are 1) a tree file that is just a simple file with a newick string per line and 2) a configuration file.

The configuration file, in its most basic form would look like:
    
     treefile = ml.bl.constr.pr.rr
     smooth = 100
     numsites = 8502
     mrca = EUDICOT Papaver_nudicaule Lonicera_etrusca
     min = EUDICOT 123
     max = EUDICOT 140
