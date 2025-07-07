# [PyPlaque.view](PyPlaque_view.md).generate_plate_readout


## PlateReadout(object)

**PlateReadout Class** 
The PlateReadout Class is aimed to contain readouts of multiple wells of a single plate 
of a Fluorescence Plaque.

Attributes:
    experiment (object, required): FluorescenceMicroscopy class object initialized with 
                parameters and data of well plate of Fluorescence Plaques loaded.

    plate_id (int, optional): Identifier for the plate. Default is 0.

    well_level_readouts (bool, optional): Flag to indicate whether to include well-level 
                readouts. Default is True.

    object_level_readouts (bool, optional): Flag to indicate whether to include object-level 
                readouts. Default is True.

Raises:
    ValueError: If both types of readouts are set to False. At least one should be True. 
    Please check again.



#### .generate\_readouts\_dataframe(self, row\_pattern='([A-Z]{1})[0-9]{2}', column\_pattern='[A-Z]{1}([0-9]{2})')

**generate_readouts_dataframe Method**

Processes a list of plaque object readouts to generate summary statistics at both levels.

Args:
    row_pattern (regex, optional): A regular expression to find the row identifier in the 
                                well name.
    column_pattern (regex, optional): A regular expression to find the column identifier in 
                                    the well name.

Returns:
    - If both well and object level readouts are present:
        abs_df_well (pd.DataFrame): A DataFrame containing well-level summary statistics.
        abs_df_object (pd.DataFrame): A DataFrame containing object-level summary statistics.
    - If only well level readouts are present:
        abs_df_well (pd.DataFrame): A DataFrame containing well-level summary statistics.
    - If only object level readouts are present:
        abs_df_object (pd.DataFrame): A DataFrame containing object-level summary statistics.
Raises:
    Any exceptions that might be raised by the methods called on plq_object_readouts 
    or during dataframe creation can be handled here, but this method does not explicitly 
    raise any errors itself.



