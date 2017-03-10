  1 #! /opt/TPperl/bin/perl -w
  2
  3 use CGI;
  4 use strict;
  5 use warnings;
  6
  7 #### my answer ####
  8
  9 #my @lines;
 10 #while (<>) {
 11 #  push @lines, $_;
 12 #}
 13 #
 14 #while (@lines){
 15 #  print pop @lines;
 16 #}
 17 #
 18
 19 #### correct answer ####
 20
 21  print reverse <>;
