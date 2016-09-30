use JSON;
use Data::Dumper;
use Text::CSV::Hashify;

#to open the text file containing JSON data


$hash_ref = hashify('data1.csv', 'item_id');
$name = $ { $hash_ref} { '41552679'};
$name1 = $ { $name } { 'short_description' };


my @data_keys = keys % { $hash_ref };

my $csv = Text::CSV->new ( { binary => 1 , eol => "\n" } )  # should set binary attribute.
or die "Cannot use CSV: ".Text::CSV->error_diag ();
open $fh, ">:encoding(utf8)", "report.csv" or die "report.csv: $!";         
$csv->print($fh, ["item_id","title","short_description","long_description","predictions","unitsOfMeasure","last_updated_at\n"]);                                       

foreach $data_key (@data_keys) {
	#$csv->eol("\n\r");
	#$csv->eol("\n");
	print "\n-----------------------------------------------------";
	$item_id = $data_key;
	$item_hash = $ { $hash_ref} { $data_key};
	my @item_keys = keys % { $item_hash };
	$print_color = "None";
	if ($ { $item_hash} { 'title' } =~ m/(Diamond color:.*<\/?li>Diamond clarity)/i) {
		$color_pattern = $1;
		$color_pattern =~ m/(:.*<)/;
		$print_color = color_validaton($1);
		print "\n" .$item_id. ":" .$print_color;
	}
	elsif ($ { $item_hash} { 'short_description' } =~ m/(Diamond color:.*<\/?li>Diamond clarity)/i) {
		$color_pattern = $1;
		$color_pattern =~ m/(:.*<)/;
		$print_color = color_validaton($1);
		print "\n" .$item_id. ":" .$print_color;
	}
	elsif ($ { $item_hash} { 'long_description' } =~ m/(Diamond color:.*<\/?li>Diamond clarity)/i) {
		$color_pattern = $1;
		$color_pattern =~ m/(:.*<)/;
		$print_color = color_validaton($1);
		print "\n" .$item_id. ":" .$print_color;
	}
	elsif ($ { $item_hash} { 'attributes.product_medium_description.0' } =~ m/(Diamond color:.*<\/?li>Diamond clarity)/i) {
		$color_pattern = $1;
		$color_pattern =~ m/(:.*<)/;
		$print_color = color_validaton($1);
		print "\n" .$item_id. ":" .$print_color;
	}
	else {
		print "\n" .$item_id. ": none";
	}
	$csv->print($fh, [$item_id,$ { $item_hash} { 'title' },$ { $item_hash} { 'short_description' },$ { $item_hash} { 'long_description' },$print_color,"",$ { $item_hash} { 'last_updated_at' }]);

}
close $fh;
sub color_validaton {
	@list = @_;
	$d_color = substr(@list[0],2 , (length(@list[0])-3));
	@valid_colors = ("I","D","D-F","E","E-F","F","F-G","G","G-H","H","H-I","D-E","I-J","J","J-K","K","K-L","L","L-M","M","N-R","S-Z");
	$flag = 0;
	foreach $color (@valid_colors) {
		if ($color eq $d_color) {
			$flag = 1;
		}
	}
	if (!$flag) {
		return "None";
	}
	else {
		return $d_color;
	}
}

print "\n-----\n";
$x = "hiiiii hello color: blue<li> asdnasdn has more than 1000 data of used ";
$y = "hiiiii hello color: blue</li> asdnasdn has more than 1000 data of used ";
$y =~ m/(Diamond color:.*<\/?li>Diamond clarity)/i;
print $1;

