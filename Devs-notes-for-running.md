Compile:

```bash
GOOS=linux GOARCH=amd64 go build main.go
```

Run:

```bash
export token=<onedata_token>

date +%s > start_time && export inputFile=missing/nac23-md5-done.txt.part1.sort.missing ; truncate  --size 0 logs.txt && echo "$inputFile" > input_file_name  &&  time ./main $token $inputFile > stdlog.log
```

Archive the work log:

```bash
sort -n logs.txt > done/nac23-md5-done.txt.part1.sort
```

Compare work log with input data:

```bash
ls -1 done/nac23-md5-done.txt.part1.sort  | xargs basename | while read -r file ; do  diff /var/kronika-md5sums/$(echo $file | cut -d '-' -f 1-2).txt.sort  done/$file  --new-line-format="" --unchanged-line-format="" > missing/$file.missing ; done ;
```

Display statistics with:

```bash
#!/usr/bin/env bash
export LC_NUMERIC="en_US.UTF-8"
input_file=$(cat input_file_name)
start_time=$(cat start_time)
ilines=$(wc -l $input_file | cut -d ' ' -f 1);
lines=$(wc -l logs.txt | cut -d ' ' -f 1) ;
seconds=`echo "$(( $(date  +%s)-$start_time))"` ;
printf "seconds: %s, files %s,  speed: %s total: %s persentageDone: %0.2f%%, etaFinishIn: %0.3f hours \n\n" $seconds $lines $(($lines/$seconds)) $ilines $(echo "($lines/$ilines)*100" | bc -l) $(echo "(($ilines-$lines)/($lines/$seconds)/60/60)" | bc -l)

all_files_with_md5=$(find /var/kronika-md5sums/ '(' -iname "bn*-md5.txt" -o -iname "nac*-md5.txt" -o -iname "mnk21-md5.txt" ')' -exec wc -l {} \; | cut -d ' ' -f1 | xargs | tr ' ' '+' | bc -l)
all_files_with_metadata=$(find /root/metadata-setter/done/ '(' -iname "bn*-md5*" -o -iname "nac*-md5*" -o -iname "mnk21-md5*" ')' -exec wc -l {} \; | cut -d ' ' -f1 | xargs | tr ' ' '+' | bc -l)
#all_files=$((3934574+3214286+36945421))
all_files=$((3180620+36790835+3934573))
printf "all files: %s, files with md5: %s, files with metadata: %s\n" $all_files $all_files_with_md5 $all_files_with_metadata


allvsmd5=$(echo "($all_files_with_md5/$all_files)*100" | bc -l)
allvsmeta=$(echo "($all_files_with_metadata/$all_files)*100" | bc -l)
metavsmd5=$(echo "($all_files_with_metadata/$all_files_with_md5)*100" | bc -l)
printf "%% of all with md5: %0.2f%%, %% of all with metadata: %0.2f%% %% of md5 with metadata: %0.2f%%\n" "$allvsmd5" "$allvsmeta" "$metavsmd5"

echo
echo "Files still not processed:"
diff <(find /var/kronika-md5sums/ -type f | cut -d '/' -f 4 | cut -d '-' -f 1 | sort | uniq) <(find /root/metadata-setter/done/ -type f | cut -d '/' -f 5 | cut -d '-' -f 1 | sort | uniq)  --new-line-format=""  --unchanged-line-format=""
```
Example output of `watch ./stats.sh`:

```bash
Every 2.0s: ./stats.sh                                                                                                                                                                                                                                                                                                            kronika-openfaas: Tue Aug 23 23:17:29 2022

seconds: 32186, files 604348,  speed: 18 total: 17 persentageDone: 30.24%, etaFinishIn: 8.940 hours

all files: 43906028, files with md5: 43906028, files with metadata: 43905930
% of all with md5: 100.00%, % of all with metadata: 100.00% % of md5 with metadata: 100.00%

Files still not processed:
onedata
```