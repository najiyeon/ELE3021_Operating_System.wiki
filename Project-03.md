# Project #3

<aside>
☁️ 2023-1 Operating System(ELE3021/12300) Project #3

: File system   
Dept. of Computer Science, Hanyang University 2021038122 Jiyeon Na

</aside>

# Design

## Multi Indirect

xv6 saves file information through direct and single indirect. The existing method has a limitation that only files corresponding to a maximum of 140 blocks can be written *(512B * 140 = 70KB)*. This project aims to implement multiindirect, to allow xv6 to handle larger files.

The disk block size (***BSIZE***) is a multiple of the size of the file system's struct dinode, allowing the file system to allocate disk blocks in a consistent and efficient manner. To do this, reduce the existing ***DIRECT*** by two to maintain the size of the struct dinode, and implement ***DOUBLE INDIRECT*** and ***TRIPLE INDIRECT***.

<br>

### Double Indirect

Double Indirect can manage files of up to ***16384 blocks*** and approximately ***8MB***.

<img src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/9de1199e-3120-425d-bf2b-fea85a1e3380"  width="800">


_Double Indirect Design_

<br>

### Triple Indirect

Triple Indirect can manage files up to approximately ***1GB***.

<img src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/40330ce4-bd5e-429d-9dd5-525a29765c41"  width="800">


_Triple Indirect Design_

<br>

## Symbolic Link

The current version of xv6 supports hard links, which are files that share the original file's inode, allowing them to have the same content and share changes. However, symbolic links are not supported in xv6. In this project, the aim is to enhance xv6 by implementing symbolic links, which are files that contain references to other files or directories by their path names.

<img src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/808b42fb-2562-4ddd-a79d-74e847d4880f"  width="900">


_Hard link & Symbolic link Design_

<br>

### Hard link

Hard links allow multiple directory entries to point to the same underlying inode, effectively sharing the same file content and metadata. Each hard link is treated as a separate file, meaning they have different names and can be accessed independently. Since all hard links point to the same inode, changes made to the file through one hard link will be immediately visible when accessed through any other hard link. The link count of the inode is incremented each time a new hard link is created. The link count represents the number of directory entries pointing to the inode. Removing one hard link (deleting the file) will decrement the link count of the inode. If the link count reaches zero, indicating that no more directory entries point to the inode, the file's content and metadata are actually deleted and the disk space is freed.

### Symbolic link

A symbolic link is a special type of file that acts as a shortcut or pointer to another file or directory. It allows a process to access the target file or directory through the symbolic link, as if directly accessing the original file or directory. In xv6, this project aims to implement symbolic links to enable this functionality. When a process accesses a symbolic link file, the operating system redirects the process to the original file or directory referenced by the symbolic link. It's important to note that if the original file or directory referenced by the symbolic link is removed, the symbolic link file itself remains. However, the data or contents of the original file or directory should not be accessible through the symbolic link anymore. This behavior ensures that the symbolic link remains valid but doesn't point to non-existent or inaccessible data.

The above features will be implemented by modifying the existing ‘***ln***’ user program in xv6.

- If the user enters a command like `ln -h [old] [new]`, the program should create a hard link where the new file becomes a hard link to the old file.
- If the user enters a command like `ln -s [old] [new]`, the program should create a symbolic link where the new file becomes a symbolic link to the old file.

## Sync

Disk I/O is generally the slowest operation among computer operations. The existing xv6 file system performs group flush for write operations, which can cause performance degradation when a process generates multiple write operations. To address this issue, we need to implement Buffered I/O where flush only occurs when the `sync` function is called.

- Modifications should be made to functions like begin_op, end_op, and commit to implement Buffered I/O instead of group flush.
- Group commit should no longer occur.
- Implement the sync() system call, which should return the number of flushed blocks on success and -1 on failure.
- When sync() is called, all dirty buffers in the current buffer should be flushed.
- If there is insufficient space in the buffer, force a sync() operation.
- If sync() is not called before a file is closed, the changes should not be reflected.

<br>

# Implement

## Multi Indirect

Changes are made to the `struct dinode` to accommodate the implementation of Double Indirect and Triple Indirect :

- `NDIRECT` is set to 10, indicating that there are ***10*** direct data block addresses.
- `DINDIRECT` is set to the number of blocks needed for double indirect addressing. In this case, it is set to ***128 * 128***.
- `TINDIRECT` is set to the number of blocks needed for triple indirect addressing, which is ***128 * 128 * 128***.
- `MAXFILE` is updated to include the new indirect block types (double and triple indirect).

```c
// fs.h
...
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))
#define DINDIRECT NINDIRECT * NINDIRECT
#define TINDIRECT DINDIRECT * NINDIRECT
#define MAXFILE (NDIRECT + NINDIRECT + DINDIRECT + TINDIRECT)

// On-disk inode structure
struct dinode {
...
  uint addrs[NDIRECT+3];   // Data block addresses
};
```

Also, `struct inode` has been modified to accommodate the changes made to `NDIRECT` in the previous modifications.

```c
// file.h
...
struct inode {
...
	uint addrs[NDIRECT+3];
};
```

It's important to note that xv6 imposes certain limits on data blocks. To handle larger files, `FSSIZE` should be set to a moderately large size.

```c
// param.h
...
#define FSSIZE       2000000  // size of file system in blocks
```

### bmap() : Double Indirect

To implement double indirect in `bmap()`, first, the code checks if the block number (`bn`) is less than `DINDIRECT`, which represents the maximum number of blocks that can be addressed using double indirect blocks. If `bn` is within the range of double indirect blocks, the code loads the double indirect block.

The overall process is similar to handling single indirect blocks, but there is an additional step of separately locating the first-level and second-level indirect blocks.

```c
// fs.c
...
static uint
bmap(struct inode *ip, uint bn)
{
...
	// Double indirect block.
  if(bn < DINDIRECT){
    // cprintf("bmap: double indirect block\n");
    // Load double indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT + 1]) == 0)
      ip->addrs[NDIRECT + 1] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    // Calculate the address of the first-level indirect block.
    if((addr = a[bn / NINDIRECT]) == 0){
      a[bn / NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    // Calculate the address of the second-level indirect block.
    bn = bn % NINDIRECT;
    if((addr = a[bn]) == 0){
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
  bn -= DINDIRECT;
```

### bmap() : Triple Indirect

Similarly, the code checks if the block number (`bn`) is less than `TINDIRECT`. If `bn` is within the range of triple indirect blocks, the code loads the triple indirect block.

The overall process is also similar to handling single indirect blocks, but with the additional step of separately locating the first-level, second-level and third-level indirect blocks.

```c
...
	// Triple indirect block.
  if(bn < TINDIRECT){
    // cprintf("bmap: triple indirect block\n");
    // Load triple indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT + 2]) == 0)
      ip->addrs[NDIRECT + 2] = addr = balloc(ip->dev);
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    // Calculate the address of the first-level indirect block.
    // cprintf("bmap: triple indirect block 1\n");
    if((addr = a[bn / DINDIRECT]) == 0){
      a[bn / DINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    // Calculate the address of the second-level indirect block.
    // cprintf("bmap: triple indirect block 2\n");
    bn = bn % DINDIRECT;
    if((addr = a[bn / NINDIRECT]) == 0){
      a[bn / NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);

    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    // Calculate the address of the third-level indirect block.
    // cprintf("bmap: triple indirect block 3\n");
    bn = bn % NINDIRECT;
    if((addr = a[bn]) == 0){
      a[bn] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    return addr;
  }
```

### itrunc() : Double Indirect

The `itrunc()` function is responsible for truncating or resizing a file to a size of 0, effectively deallocating all the blocks associated with the file. However, the existing function implementation only handles direct and single indirect blocks. To support double indirect and triple indirect blocks, the `itrunc()` function needs to be modified.

In the modified code, the double indirect block is first read using `bread()` function, and the pointer to its data is stored in `a`. Then, a loop iterates over the entries in the double indirect block. For each entry that is not zero, the corresponding single indirect block is read using `bread()` function, and the pointer to its data is stored in `b`. Another loop iterates over the entries in the single indirect block, freeing each data block using `bfree()` function.

After processing all the blocks, the single indirect block and double indirect block are freed, and the corresponding entries in `ip->addrs` array are set to zero.

```c
// fs.c
...
static void
itrunc(struct inode *ip)
{
...
	// Double indirect block.
  if(ip->addrs[NDIRECT + 1]){
    // Read the double indirect block.
    bp = bread(ip->dev, ip->addrs[NDIRECT + 1]);
    a = (uint*)bp->data;

    // Iterate over the double indirect block.
    for(j = 0; j < NINDIRECT; j++){
      if(a[j]){
        // Read the single indirect block.
        bp2 = bread(ip->dev, a[j]);
        b = (uint*)bp2->data;

        // Iterate over the single indirect block.
        for(k = 0; k < NINDIRECT; k++){
          if(b[k])
            bfree(ip->dev, b[k]);
        }

        // Free the single indirect block.
        brelse(bp2);
        bfree(ip->dev, a[j]);
      }
    }
    // Free the double indirect block.
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT + 1]);
    ip->addrs[NINDIRECT + 1] = 0;
  }
```

### itrunc() : Triple Indirect

Similarly, the triple indirect block is first read using the `bread()` function, and the pointer to its data is stored in `a`. Then, a loop iterates over the entries in the triple indirect block. For each entry that is not zero, the corresponding double indirect block is read using `bread()` function, and the pointer to its data is stored in `b`. Another loop iterates over the entries in the double indirect block. For each entry that is not zero, the corresponding single indirect block is read using `bread()` function, and the pointer to its data is stored in `c`.

A nested loop then iterates over the entries in the single indirect block, freeing each data block using the `bfree()` function. After processing all the blocks, the single indirect block, double indirect block, and triple indirect block are freed, and the corresponding entry in `ip->addrs` array is set to zero for the triple indirect block.

```c
...
	// Triple indirect block.
  if(ip->addrs[NDIRECT + 2]){
    // Read the triple indirect block.
    bp = bread(ip->dev, ip->addrs[NDIRECT + 2]);
    a = (uint*)bp->data;

    // Iterate over the triple indirect block.
    for(j = 0; j < NINDIRECT; j++){
      if(a[j]){
        // Read the double indirect block.
        bp2 = bread(ip->dev, a[j]);
        b = (uint*)bp2->data;

        // Iterate over the double indirect block.
        for(k = 0; k < NINDIRECT; k++){
          if(b[k]){
            // Read the single indirect block.
            bp3 = bread(ip->dev, b[k]);
            c = (uint*)bp3->data;

            // Iterate over the single indirect block.
            for(l = 0; l < NINDIRECT; l++){
              if(c[l])
                bfree(ip->dev, c[l]);
            }

            // Free the single indirect block.
            brelse(bp3);
            bfree(ip->dev, b[k]);
          }
        }

        // Free the double indirect block.
        brelse(bp2);
        bfree(ip->dev, a[j]);
      }
    }

    // Free the triple indirect block.
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT + 2]);
    ip->addrs[NDIRECT + 2] = 0;
  }

  ip->size = 0;
  iupdate(ip);
}
```

## Symbolic Link

Modify the ***ln*** program to enable the creation of symbolic links using the `ln -s [old] [new]` command.

```c
// ln.c
...
  if(argc != 4){
    printf(2, "Usage: ln old new\n");
    exit();
  }

  // Hard link
  if(argv[1] == "-h"){
    if(link(argv[2], argv[3]) < 0)
      printf(2, "link %s %s: failed\n", argv[2], argv[3]);
    exit();
  }

  // Symbolic link
  if(argv[1] == "-s"){
    if(symlink(argv[2], argv[3]) < 0)
      printf(2, "symlink %s %s: failed\n", argv[2], argv[3]);
    exit();
  }
```

Add the `T_SYMLINK` type to the ***‘stat.h’*** file to indicate a symbolic link file.

```c
// stat.h
...
#define T_SYMLINK 4 // Symbolic Link
```

Create a `symlink` system call that generates symbolic links.

```c
// sysfile.c
...
// Create the path new as a link to the original inode old.
int
sys_symlink(void)
{
  char *new, *old;
  struct inode *newip = 0;
  struct inode *ip = 0;

  // Get the old and new paths
  if(argstr(0, &old) < 0 || argstr(1, &new) < 0)
    return -1;

  begin_op();

  // Create the new inode
  newip = create(new, T_SYMLINK, 0, 0);
  if(newip == 0)
    goto bad;

  // Get the inode of the old path
  if((ip = namei(old)) == 0){
    goto bad;
  }

  ilock(ip);
  // Check if the old path is a directory (directory cannot be linked)
  if(ip->type == T_DIR){
    iunlock(ip);
    goto bad;
  } 

  // Write the old path to the new inode
  newip->size = strlen(old);
  if(writei(newip, old, 0, newip->size) != newip->size){
    iunlock(ip);
    goto bad;
  }

  iunlock(newip);
  iunlock(ip);
  end_op();

  return 0;

  bad:
  iunlock(newip);
  end_op();
  return -1;
}
```

Modify `sys_open` to allow opening the original file when accessing a symbolic link file.

```c
// sysfile.c
...
int
sys_open(void)
{
...
	if(!(omode & O_LIST)){
      // Redirection for symbolic link file
      while(ip->type == T_SYMLINK){
        char buf[512];
        memset(buf, 0, sizeof(buf));
        // Read the path from the symbolic link file
        readi(ip, buf, 0, ip->size);
        iunlock(ip);
        // Get the inode of the path
        ip = namei(buf);
        if(ip == 0){
          end_op();
          return -1;
        }
        ilock(ip);
      }
    }
```

After modifying the `open` function, an issue arose when running the ***ls*** command, where instead of reading the metadata information of the symbolic link file, it was reading the metadata of the original file. To address this problem, the following steps were taken:

Added a new `O_LIST` omode.

```c
// fcntl.h
...
#define O_LIST 0x400
```

Updated the ***ls*** program to pass `O_LIST` as an argument to the `open` function.

```c
// ls.c
...
if((fd = open(path, 1024)) < 0){
    printf(2, "ls: cannot open %s\n", path);
    return;
  }
```

Modified the `stat` function to include `O_LIST` as an argument for `open`.

```c
// ulib.c
...
int
stat(const char *n, struct stat *st)
{
...
  fd = open(n, O_LIST);
```

## Sync

Within the existing code, add the condition `log.lh.n > (LOGSIZE - MAXOPBLOCKS)` to set `do_commit = 1;` and replace the code section for '*do_commit*' with a call to `sync()`.

```c
// log.c
...
void
end_op(void)
{
	int do_commit = 0;

  acquire(&log.lock);
  log.outstanding -= 1;
  if(log.committing)
    panic("log.committing");
	if(log.outstanding == 0 && log.lh.n > (LOGSIZE - MAXOPBLOCKS)){
		do_commit = 1;
  } else {
    // begin_op() may be waiting for log space,
    // and decrementing log.outstanding has decreased
    // the amount of reserved space.
    wakeup(&log);
  }
  release(&log.lock);
	
	if(do_commit){
    sync();
	}
}
```

The `sync()` function was created based on the existing commit section within `end_op()`.

```c
// log.c
...
int
sync(void)
{
  int dirtybuf = log.lh.n;

	log.committing = 1;

  // Flush data in the buffer cache to disk
  commit();
  acquire(&log.lock);
  log.committing = 0;
  wakeup(&log);
  release(&log.lock);

  // If success, return the number of blocks that flushed to disk
  if(log.lh.n <= 0){
    // cprintf("sync: %d buffer flushed\n", dirtybuf);
    return dirtybuf;
  }
  else
    return -1;
}
```

# Result

**Execution environment:**

```bash
OS: macOS 13.3.1 22E261 arm64
Host: MacBookPro17,1
Kernel: 22.4.0
CPU: Apple M1
GPU: Apple M1
Memory: 3006MiB / 16384MiB
```

exectution process 1 : Enter the following command in the ***xv6-public*** folder.

```bash
./mk.sh
./bootxv6.sh
```

exectution process 2 : If xv6 boots normally, run test programs.

```bash
$ test_indirect
$ test_sync
```

## Multi Indirect

<img width="231" alt="1" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/07c5a357-1a92-42c3-bb86-911d2bddf484">

<img width="313" alt="2" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/55a46784-3b42-4413-85ae-85572276abc3">


As evident from the test code execution results, it is clear that the 8MB file can be successfully written and read. Furthermore, the presence of the large file can be confirmed using the ***ls*** command.

## Symbolic Link

<img width="311" alt="3" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/1ea289c2-b9f1-4ad7-a040-d799dc0d70aa">

<img width="474" alt="4" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/f3c41b04-c13f-4d22-b2d7-e777f20fdd7e">

<img width="395" alt="5" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/e98cc9e5-d7c0-4e77-8367-26fe763176ce">


As evident from the above results, using the command `ln -s README symfile` correctly generates the symbolic link file ***symfile*** and the `ls` command accurately displays its metadata. Furthermore, executing `cat symfile` correctly redirects and displays the contents of the ***README*** file. Moreover, deleting the original file with `rm README` prevents the symbolic link file from being opened, confirming the proper functionality of the symbolic link.

## Sync

<img width="258" alt="6" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/83c3db52-caa4-474a-a56f-47853843ad27">


<img width="244" alt="7" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/1be01594-2ef1-4e89-a558-c8ba355647aa">


<img width="237" alt="8" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/7305671d-7a89-468a-b26e-6b459b88ba51">


<img width="236" alt="9" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/06b19db2-31bc-4d52-9e8b-102348960e2a">


<img width="237" alt="10" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/d3ec46fc-0df3-46be-8df7-1a7a4c858e33">


<img width="287" alt="11" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/afbe73e8-a01d-46cd-99b0-9358b7ae6561">


<img width="292" alt="12" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/fc6502ff-0344-432e-b74f-92f646b52aec">


As you can see in the above result, when the buffer becomes full, it triggers a call to `sync()`. Subsequently, the `sync()` operation ensures that all dirty blocks are successfully flushed. This confirms the proper functioning of the `sync()` operation.

# Trouble shooting

## Panic during multi indirect test

During the testing process of writing to a 16MB file, a consistent error message was encountered: ‘*lapicid 0: panic: balloc: out of blocks*’. While the code implementation for multi-indirect blocks appears to be correct, it seems that the panic is triggered by an issue related to pointers. Or it can be related to the flushing mechanism because of the sync implemented. However, the precise cause could not be identified.


<img width="827" alt="13" src="https://github.com/najiyeon/ELE3021_Operating_System/assets/113894257/01a0e67d-e59e-4cad-9aa7-75cfc2616f3c">
