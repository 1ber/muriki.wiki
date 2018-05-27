# How Muriki works
Muriki try to simplify the task of read data from files and persist it in databases. For now it can read data from csv and fixed length files and persist it. For now it can import data from a file to a single table on an specified database.

# How to uset it
You can install it with pip (pip install muriki). Check the tutorial folder to an use sample.

``@data_entity( database_engine = Sql.Sqlite, database_name='mlb_players.db' )``
``class Mlb( object ):``
    ``@auto_data_property(``
        ``data_type=int,``
        ``sql_column_type=Sql.ColumnType.AUTO_INCREMENT,``
         ``white_space_behaviour=WhiteSpaceBehaviour.COLLAPSE``
    ``)``
    ``def _id():``
        ``pass``

The data_entity decorator is mean to be used in the class that will be instantiated  in each row read from the file(s). This will be also the name of the table created (if not exists) in the specified database. In this case the data will be persisted in a Sqlite database with the file name: mlb_players.db

The auto_data_property decorator is mean to specify data fields read from the file and persisted as columns in the database.
`class ColumnType(Enum):
        AUTO_INCREMENT = 0      #An self increment index column
        PRIMARY_KEY = 1         #Non repeting data, used to index table
        INDEX = 2               #Secondary index, can repeat
        SIMPLE = 3              #Common data
`


