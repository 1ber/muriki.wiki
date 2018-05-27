# How Muriki works
Muriki try to simplify the task of read data from files and persist it in databases. For now it can read data from csv and fixed length files and persist it. For now it can import data from a file to a single table on an specified database.

# How to uset it
You can install it with pip (pip install muriki). Use samples:

`
@data_entity( database_engine = Sql.Sqlite, database_name='mlb_players.db' )
class Mlb( object ):
    @auto_data_property(
        data_type=int,
        sql_column_type=Sql.ColumnType.AUTO_INCREMENT,
         white_space_behaviour=WhiteSpaceBehaviour.COLLAPSE
    )
    def _id():
        pass
`


