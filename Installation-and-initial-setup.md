# Install
1. Download zip
2. Unzip local folder
3. Connect PostgreSQL database (psql, CerebroSQL, dbeaver, )
4. Run script Install.sql

## initial setup
1. Registry "Division"

Execute the command: select dbliner.add_division('<Division_name>', '<Division owner>', '<Division comment>');

2. Registry "Space"

Execute the command: select dbliner.add_space('<Space name>', '<Space owner>', division_id, '<Space comment>', <Space_status>); 
Where
Space_status => 0 - enable, 1 - disabla