`Error in if (nzchar(SHLIB_LIBADD)) SHLIB_LIBADD else character() : argument is of length zero`



> mconf <- readLines(file.path(R.home(),paste0("etc", Sys.getenv("R_ARCH")),"Makeconf"))
> SHLIB_EXT <- sub(".*= ", "", grep("^SHLIB_EXT", mconf, value = TRUE))
> SHLIB_LIBADD <- sub(".*= ", "", grep("^SHLIB_LIBADD", mconf, value = TRUE))
> SHLIB_EXT
character(0)
> SHLIB_LIBADD
character(0)
> R.home()
[1] "/gpfs/runtime/cbc_conda/cbc_conda_v1_root/envs/cbc_conda_v1/lib64/R"
> file.path(R.home(),paste0("etc", Sys.getenv("R_ARCH")),"Makeconf")
[1] "/gpfs/runtime/cbc_conda/cbc_conda_v1_root/envs/cbc_conda_v1/lib64/R/etc/Makeconf"

Must reinstall R to restore the Makeconf file (which was empty, causing the above error)