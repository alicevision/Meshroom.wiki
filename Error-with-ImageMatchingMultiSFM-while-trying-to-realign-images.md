Hi,

I'm getting an error trying to realign failed images with MultiSFM

Made 6 StructureFromMotion successfully with Live Reconstruction (each one containing new part of my scan) and some failed. So I tried to reprocess them in two ways : 

Duplicate image in a new folder called "Failed" and process it with Live reconstruction. It failed at ImageMatchingMultiSFM. 

I also tried to reprocess a previous group by create an ImageMatchingMultiSFM node and put my partialy failed group as Input, my last sucessfull SFM as Input B, and the failed group as MatchingFolder. It failed again.

Am I missing something? Wrong way to do it? 

Thanks for your help

![](https://imgur.com/L7EBbnv)

Program called with the following parameters:
 * featuresFolders =  = [C:/Users/Shadow/Desktop/VillaMix/MeshroomCache/FeatureExtraction/edc81f7eb1c87654292bcfdc8529dfa265f2a9d0]
 * input = "C:/Users/Shadow/Desktop/VillaMix/MeshroomCache/CameraInit/5ae49fa4ab773fab9050d71c16b1568618fb1ae0/cameraInit.sfm"
 * inputB = "C:/Users/Shadow/Desktop/VillaMix/MeshroomCache/StructureFromMotion/a8ab85a289085dc37b95da2ad170ced491457775/sfm.abc"
 * matchingMode = "a/a+a/b"
 * maxDescriptors = 500
 * minNbImages = 200
 * nbMatches = 50
 * output = "C:/Users/Shadow/Desktop/VillaMix/MeshroomCache/ImageMatchingMultiSfM/ec68e9306d689482d2468e7ebb2fdb4553ea6380/imageMatches.txt"
 * outputCombinedSfM = "C:/Users/Shadow/Desktop/VillaMix/MeshroomCache/ImageMatchingMultiSfM/ec68e9306d689482d2468e7ebb2fdb4553ea6380/combineSfM.sfm"
 * tree = "C:\Users\Shadow\Desktop\Meshroom-2019.2.0\aliceVision\share\aliceVision\vlfeat_K80L3.SIFT.tree"
 * verboseLevel = "info"
 * weights = ""

