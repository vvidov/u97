[📋 Table of Contents](../toc.md)

---

# columnsorted

The extended trigger columnSorted is fired when the user clicks a column header in the list view, thereby sorting the list view according to that column, in ascending or descending order. 

    trigger columnSorted
    params
       numeric columnid : in
       string sortingorder : in ; ASC | DESC
    endparams
    
    end ; trigger columnSorted

## Parameters

  * columnid returns the column number in the list view, counting from 1 

  * sortingorder returns:

    * ASC if the sorting order is ascending 

    * DESC if the sorting order is descending 

## Widget

Tree